# Architecture

How proxy-port is put together, why the concurrency is shaped the way it is, and
where to add things. Read this before changing the engine — several behaviours
that look incidental are load-bearing.

- [Request path](#request-path)
- [Package layout](#package-layout)
- [Core types](#core-types)
- [Concurrency model](#concurrency-model)
- [Load balancer](#load-balancer)
- [Reload and shutdown](#reload-and-shutdown)
- [Invariants](#invariants)
- [Extending](#extending)
- [Performance decisions](#performance-decisions)

## Request path

```
client ──▶ listener (per rule, xN with reuseport) ──▶ handleTCP / serveUDP ──▶ pool.pick ──▶ upstream
```

Nothing sits between accept and relay: no proxying layer, no per-connection
buffers on the TCP path, no protocol parsing. The forwarder is deliberately L4
only.

## Package layout

```
main.go                      CLI: flags, subcommands, signal wiring
internal/config/             YAML load → validate → resolve into forward.Rule
internal/forward/
  rule.go                    Rule, Upstream, spec parsing, config hashing
  supervisor.go              owns ruleRunners, diffs reloads
  runner.go                  per-rule listeners, semaphore, waitgroups
  tcp.go                     TCP relay + failover dialling
  udp.go                     UDP demux, per-client sessions, reaper
  pool.go                    balancing strategies + passive health
  listener_unix.go           socket options (SO_REUSEADDR/SO_REUSEPORT)
  listener_other.go          same API for non-unix, reuseport degrades to 1
```

`internal/config` depends on `internal/forward`, never the reverse — the engine
knows nothing about YAML.

## Core types

**`forward.Rule`** — one fully-resolved forwarding mapping: protocol, listen
address, upstreams, balancing strategy, and every tunable already flattened (no
pointers, no "inherit" state). Built either by `config.Resolve()` or
`forward.ParseRule("[proto://]LISTEN=REMOTE")`.

Two methods matter:

- `Key()` → `proto/listen`. A rule's identity — what it binds to. Two rules with
  the same key cannot run simultaneously.
- `SameConfig(other)` → whether anything behaviour-affecting differs. Used to
  decide whether a reload must replace a running rule.

**`forward.Upstream`** — `{Addr string, Weight int}`.

**`forward.Supervisor`** — the public surface: `NewSupervisor(verbose)`,
`Run(ctx, rules)`, `Reload(rules)`, `Stop()`. Owns one `ruleRunner` per rule,
keyed by `Rule.Key()`.

**`ruleRunner`** (internal) — owns one rule's listener sockets, its concurrency
semaphore, its upstream pool, and two WaitGroups.

**`pool`** (internal) — per-rule load balancer over the rule's upstreams.

## Concurrency model

Per rule:

- **`reuseport` listener sockets.** Each gets its own accept loop (TCP) or receive
  loop (UDP). The kernel hashes connections/datagrams to a socket, so loops do not
  coordinate.
- **One goroutine per TCP connection.** `handleTCP` runs the client→upstream
  direction inline and spawns exactly one more goroutine for upstream→client — two
  directions, one extra goroutine.
- **One goroutine per UDP client session** pumping upstream replies, plus one
  reaper per receive loop.

Two WaitGroups with deliberately different lifetimes:

| WaitGroup | Tracks | Why separate |
|---|---|---|
| `loopWG` | accept loops / UDP serve loops | Must finish as soon as listeners close, so accepts stop immediately. |
| `connWG` | in-flight TCP handlers | Must be allowed to *drain* after accepts stop, bounded by `drain_timeout`. |

Collapsing them would mean either dropping live connections on reload or hanging
shutdown on a long-lived connection.

**Load shedding is non-blocking.** The per-rule semaphore is acquired with a
non-blocking `select`; at the cap the freshly accepted connection is closed at
once. Making this block would queue work unboundedly and invite FD exhaustion —
exactly what the cap exists to prevent.

**Forced teardown without a watcher goroutine.** Each connection registers a
`context.AfterFunc` that closes both sockets if the runner's context is cancelled
(which only happens after the drain window expires). Closing the sockets is what
unblocks the in-flight `io.Copy` calls. Using `AfterFunc` instead of a per-conn
watcher goroutine keeps the cost at zero while the connection is healthy.

## Load balancer

`pool.pick(clientKey)` chooses an upstream index for each **new** connection or
session — never per packet. It is lock-free and allocation-free.

**Weight expansion.** Weights become a slice of repeated indices (`[3,1]` →
`[0,0,0,1]`) so weighted selection is an index lookup rather than arithmetic.
Weights are GCD-reduced first (`100:300` → `1:3`) and capped at `maxWeight`
(1000), so `expanded` stays small no matter what the config says.

**Strategies.**

| Strategy | State | Notes |
|---|---|---|
| `weighted` | sharded atomic cursors | Cursor is sharded across cache-line-padded counters selected by the client-key hash, so independent clients never contend on one line. Shard count is `GOMAXPROCS` rounded up to a power of two, capped at 64 (≤ 4 KiB per rule). |
| `least_conn` | one atomic counter per upstream | Intentionally global across all of a rule's loops — that is the semantics. Every `pick` must be paired with exactly one `done` or `fail`. |
| `iphash` | none (read-only) | FNV-1a over the client IP bytes; no allocation. |

**Passive health.** Each upstream has an atomic `downUntil` deadline (0 = up). A
failed dial stores `now + fail_cooldown`; `pick` skips parked backends and callers
try the next one, at most once per upstream. A successful dial clears the
deadline. There is no probing goroutine.

One `pool` is shared by all of a rule's loops, so balancing decisions are global
across cores even though the sockets are not.

## Reload and shutdown

`Supervisor.Reload(desired)` diffs by `Rule.Key()`:

| Case | Action |
|---|---|
| key present in both, `SameConfig` | leave the runner untouched |
| key present in both, config differs | stop + drain old runner, start a new one |
| key only in desired | start |
| key only in running | stop + drain |

`ruleRunner.stop(drainTimeout)`:

1. Close the listeners — accepts halt immediately.
2. Wait for `loopWG` (loops exit on `net.ErrClosed`).
3. Wait for `connWG` up to `drain_timeout`.
4. Cancel the context — the `AfterFunc` hooks force-close stragglers.

Step 2 is why the TCP accept loop must exit on `net.ErrClosed` *even before* the
context is cancelled; otherwise `loopWG.Wait` blocks forever.

## Invariants

Changes must preserve these. Each has a test.

1. **A bad config never crashes a live forwarder.** Reload errors are logged; the
   previous config keeps serving. Do not turn reload/parse errors into fatals.
2. **In-flight connections survive reload of an unchanged rule.** Diff by
   `Key()`; `SameConfig` excludes `DrainTimeout` (shutdown-only).
3. **Shutdown is bounded.** Listeners first, then `connWG` with a deadline, then
   forced close. Never unbounded waits.
4. **Load shedding never blocks.** Non-blocking semaphore acquire; close on
   overflow.
5. **`reuseport >= 1` everywhere** it is resolved or validated.
6. **The pick path stays lock-free and allocation-free.** It runs on every new
   connection; benchmarks assert 0 allocs.
7. **Every `pick` is paired** with exactly one `done` (success/close) or `fail`
   (dial error), or `least_conn` counters leak.

## Extending

### Add a balancing strategy

1. Add the name constant and accept it in `ValidBalance` / `parseStrategy`
   (`pool.go`).
2. Add a `case` in `pool.pick`. Keep it allocation-free; use atomics rather than
   locks. If it needs per-upstream state, add an atomic field to `upstreamState`.
3. If it needs a client identity, it arrives as the `key uint64` argument
   (currently a hash of the client IP; `clientKeyTCP` / `clientKeyUDP`).
4. Tests: distribution, plus behaviour when backends are parked down. Add a case
   to `BenchmarkPoolPick` to keep the alloc count honest.
5. Document it in [CONFIGURATION.md](CONFIGURATION.md#load-balancing) and the
   starter config in `internal/config/config.go`.

### Add a tunable

1. Field on `config.Defaults` (value) **and** `config.RuleSpec` (pointer, so
   "unset" stays distinguishable from "explicit zero").
2. Seed it in `builtinDefaults()`, validate it in `Validate()`, and wire it in
   `Resolve()` via the matching `pick*` helper.
3. Add it to `forward.Rule` and include it in `configHash()` — otherwise a reload
   that only changes your field will not restart the rule.
4. Document it in [CONFIGURATION.md](CONFIGURATION.md#defaults), the starter
   config string, and the README if user-facing.

### Add a protocol

`Rule.Proto` is validated in both `config.Validate` and `forward.ParseRule`, and
`ruleRunner.start` branches on it. A new protocol needs: validation, a
`start<Proto>` that opens listeners via the build-tagged helpers, a serve/handle
function, and participation in the `loopWG`/`connWG` discipline above so reload
and drain keep working.

### Change socket options

`listener_unix.go` and `listener_other.go` must stay in sync — same functions,
same semantics, with the non-unix build degrading `reuseport > 1` to a single
listener rather than failing. Test on Linux (`splice`, `SO_REUSEPORT`) and at
least build for another OS.

## Performance decisions

Context for choices that otherwise look arbitrary:

- **`io.Copy` on `*net.TCPConn`, not a manual buffer loop.** It hits Go's
  `ReadFrom` fast path, which on Linux is `splice(2)`: payload bytes move
  in-kernel and never enter userspace. A hand-rolled loop would be slower and
  allocate.
- **Half-close instead of full teardown.** When one direction EOFs, only that
  peer's write half is closed, so request/response protocols see EOF without
  killing the other direction mid-flight.
- **`netip.AddrPort` as the UDP session key.** Comparable, so it is a map key
  directly — no per-datagram `*net.UDPAddr` allocation or `String()` call.
- **Pooled 64 KiB UDP buffers.** Buffer memory tracks *concurrent* sessions
  rather than cumulative churn, which matters for short-lived DNS-style traffic.
- **Padded, sharded weighted cursor.** Without padding, "separate" atomic cursors
  would share a cache line and ping-pong between cores, defeating the sharding.
- **Per-loop UDP session maps.** Since the kernel pins a client's datagrams to one
  reuseport socket, each loop can own its map with no cross-core locking.

Numbers and how to reproduce them: [CONTRIBUTING.md](../CONTRIBUTING.md#benchmarks-and-profiling).
