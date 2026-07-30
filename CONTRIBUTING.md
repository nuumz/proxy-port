# Contributing

Thanks for considering a contribution. This is a small, focused project: an L4
TCP/UDP port forwarder. Changes that keep it small and fast are the easiest to
land.

## Getting set up

Requires **Go 1.25+**. There are only two dependencies (`golang.org/x/sys`,
`gopkg.in/yaml.v3`) and no code generation.

```bash
git clone https://github.com/nuumz/proxy-port.git && cd proxy-port
make build      # static binary via CGO_ENABLED=0
make test       # go test ./...
make vet        # go vet ./...
make fmt        # gofmt -w .
```

Before pushing:

```bash
make fmt vet test
go test ./internal/forward/ -race     # when touching goroutines, locks or atomics
```

`-race` is not optional for concurrency changes — the engine's correctness lives
almost entirely in its concurrency.

CI runs the same checks on every push and pull request — `gofmt`, `go vet`,
build, tests, the race detector, and a cross-compile matrix (linux/darwin/windows
× amd64/arm64) — plus an **allocation regression check** that fails the build if
`BenchmarkForwardTCP` or any `BenchmarkPoolPick` case starts allocating. Running
the commands above locally first is the quickest way to keep it green.

## Running a single test

```bash
go test ./internal/forward/ -run TestForwardTCPLoadBalance -v
go test ./internal/config/  -run TestValidateErrors -v
```

## Benchmarks and profiling

```bash
make load                                    # throughput through the forwarder

# allocation profile of the data paths
go test -run '^$' -bench 'BenchmarkForward' -benchmem ./internal/forward/

# upstream selection under full parallelism, per strategy
go test -run '^$' -bench 'BenchmarkPoolPick' -benchmem ./internal/forward/

# tail latency + GC behaviour (gated so it never runs in the normal suite)
PROXY_LAT=1 go test ./internal/forward/ -run TestTCPLatencyProfile -v
PROXY_LAT=1 GOGC=off GOMEMLIMIT=1GiB go test ./internal/forward/ -run TestTCPLatencyProfile -v
```

Expected shape of the results (loopback, in-process echo upstream):

- `BenchmarkForwardTCP` — **0 allocs/op**. If a change makes this non-zero, the
  TCP data path has left the `splice` fast path. Treat that as a regression.
- `BenchmarkForwardUDP` — **2 allocs/op**.
- `BenchmarkPoolPick/*` — **0 allocs/op** for every strategy.

Absolute ns/op figures move a lot between machines and are noisy on shared CI
runners; run with `-count=4` and compare within one machine before concluding
anything.

## What changes need

**Tests.** Test real behaviour — forwarding, reload diffing, drain, parsing,
balancing distribution, failover — not implementation details. There is an
in-process echo-server harness in `internal/forward/bench_test.go`, and helpers
like `baseRule` / `ups(...)` / `freePort(t)` in the neighbouring test files. Tests
live next to the code they cover.

**Invariants preserved.** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#invariants)
lists them. In short: a bad config never crashes a live forwarder; in-flight
connections survive reload of an unchanged rule; shutdown is bounded; load
shedding never blocks; the pick path stays lock-free and allocation-free.

**Docs updated when behaviour changes.** A new flag or config key means updating
[docs/CONFIGURATION.md](docs/CONFIGURATION.md), the `starterConfig` string in
`internal/config/config.go`, and the README if it is user-facing. Keeping the
starter config in sync matters — `proxy-port init` output is tested for validity.

## Code style

- Idiomatic Go, `gofmt`ed. No lint config beyond `go vet`.
- **Comments explain _why_, not _what_** — especially for the concurrency and
  socket reasoning. Match the density of the surrounding code; the tricky parts
  are commented heavily and the obvious parts not at all.
- Prefer the standard library. New dependencies need a real justification: the
  whole point of the binary is that it has almost none.

## Commits and pull requests

[Conventional Commits](https://www.conventionalcommits.org/):

```
feat(forward): add least_conn balancing
fix(config): reject weights above the cap
perf(forward): shard the weighted cursor
test(forward): cover drain on rule replacement
docs: document the reload diffing rules
chore(release): bump goreleaser action
refactor(udp): pool the relay buffers
```

Keep a PR to one logical change. In the description, say what you measured if the
change is performance-related — this project's claims are all backed by
benchmarks, and new ones should be too.

Do not commit the built `proxy-port` binary (it is gitignored).

## Reporting bugs

Include:

- version (`proxy-port version`), OS and architecture
- the rule or config that reproduces it (redact real hostnames)
- what you expected and what happened, with log output — `-v` logs every
  connection open/close and is usually the fastest way to see the shape of a
  problem

Concurrency bugs are the most valuable and hardest to spot: if you can reproduce
one under `go test -race`, that alone is a great issue.

## Releasing

Maintainers: see [docs/RELEASING.md](docs/RELEASING.md).
