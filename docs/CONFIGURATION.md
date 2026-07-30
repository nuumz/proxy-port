# Configuration reference

proxy-port can be driven entirely from the command line, entirely from a YAML
file, or both at once. This page documents every flag and key.

- [Command line](#command-line)
- [Rule specs (`-L`)](#rule-specs--l)
- [Config file](#config-file)
- [Defaults](#defaults)
- [Rule fields](#rule-fields)
- [Load balancing](#load-balancing)
- [Precedence and merging](#precedence-and-merging)
- [Hot reload](#hot-reload)
- [Signals](#signals)
- [Tuning guide](#tuning-guide)

## Command line

```
proxy-port [-c config.yaml] [-L LISTEN=REMOTE ...] [-v]
proxy-port init [path]        write a starter config
proxy-port version            print build version, commit and date
```

| Flag | Description |
|---|---|
| `-c PATH` | Config file to load. Overrides the search path; a missing file is an error. |
| `-L LISTEN=REMOTE` | A forwarding rule. Repeatable. Appended on top of any config file. |
| `-v` | Verbose: log every connection open and close. Forces verbose even if the config sets `log.verbose: false`. |
| `-version` | Print the build version and exit (same as `proxy-port version`). |

`proxy-port init [path]` writes a commented starter config. With no path it
writes to `$XDG_CONFIG_HOME/proxy-port/config.yaml` (or
`~/.config/proxy-port/config.yaml`). It refuses to overwrite an existing file.

### Config search path

With no `-c`, the first existing file wins:

1. `./proxy-port.yaml`
2. `$XDG_CONFIG_HOME/proxy-port/config.yaml`
3. `~/.config/proxy-port/config.yaml`

If none exists, `-L` rules alone are used. With neither a config nor `-L`, startup
fails with a usage error.

## Rule specs (`-L`)

```
[proto://]LISTEN=REMOTE[,REMOTE...]
```

- **proto** — `tcp://` (default) or `udp://`, case-insensitive.
- **LISTEN** — local bind address: `:6379` (all interfaces), `127.0.0.1:8080`
  (loopback only), `0.0.0.0:5432`.
- **REMOTE** — one or more upstreams, comma-separated. Each may carry a
  `#weight` suffix (positive integer, max `1000`; defaults to `1`).

```bash
proxy-port -L :6379=10.0.0.5:6379                          # simplest form
proxy-port -L udp://:53=8.8.8.8:53                         # UDP
proxy-port -L :80=10.0.0.1:80,10.0.0.2:80#3                # balanced, 1:3 split
proxy-port -L :443='[2001:db8::1]:443,[2001:db8::2]:443'   # IPv6 upstreams
```

Rules created this way inherit the built-in defaults below; use a config file when
you need per-rule tunables.

## Config file

```yaml
defaults:                 # applied to every rule unless the rule overrides it
  tcp_nodelay: true
  tcp_keepalive: 30s
  dial_timeout: 10s
  balance: weighted
  fail_cooldown: 10s
  max_connections: 0
  read_buffer: 0
  write_buffer: 0
  reuseport: 1
  drain_timeout: 15s

rules:
  - name: redis           # optional label, only used in logs
    proto: tcp            # tcp (default) or udp
    listen: ":6379"
    remote: "192.168.1.10:6379"
    max_connections: 5000 # per-rule override

  - name: api
    listen: ":8080"
    balance: least_conn
    remotes:              # multiple upstreams => load balanced
      - "10.0.0.1:80"
      - "10.0.0.2:80"
      - "10.0.0.3:80#2"

  - name: dns
    proto: udp
    listen: ":53"
    remote: "8.8.8.8:53"

log:
  verbose: false
```

**Durations** accept Go syntax (`30s`, `1m`, `500ms`) **or** a bare number, which
is read as seconds (`dial_timeout: 90` means 90 seconds).

## Defaults

Every key below may appear under `defaults:` (applies to all rules) and be
overridden inside a single rule. The "0 means" column is what an explicit zero
does — distinct from omitting the key, which inherits.

| Key | Type | Default | 0 means | Notes |
|---|---|---|---|---|
| `tcp_nodelay` | bool | `true` | — | Disables Nagle. Keep on for small request/response traffic. |
| `tcp_keepalive` | duration | `30s` | disabled | Detects dead peers so half-open connections are reaped. |
| `dial_timeout` | duration | `10s` | no timeout | Per-attempt upstream dial timeout; each failover attempt gets its own. |
| `balance` | string | `weighted` | — | `weighted`, `least_conn`, or `iphash`. Only meaningful with multiple upstreams. |
| `fail_cooldown` | duration | `10s` | falls back to 10s | How long a backend stays parked after a failed dial. |
| `max_connections` | int | `0` | unlimited | Per-rule cap on concurrent connections; excess connections are closed immediately. |
| `read_buffer` | int (bytes) | `0` | OS default | Socket `SO_RCVBUF`. |
| `write_buffer` | int (bytes) | `0` | OS default | Socket `SO_SNDBUF`. |
| `reuseport` | int | `1` | invalid (must be ≥ 1) | Listener sockets per rule. `> 1` spreads TCP accepts / UDP receives across cores. |
| `drain_timeout` | duration | `15s` | force-close immediately | Max wait for in-flight connections on stop or rule replacement. |

`log.verbose` (bool, default `false`) logs each connection open/close.

### Unset vs. explicit zero

Per-rule keys are pointers internally, so the two cases differ:

```yaml
defaults:
  tcp_keepalive: 30s
rules:
  - listen: ":1"
    remote: "h:1"
    # tcp_keepalive omitted  -> inherits 30s
  - listen: ":2"
    remote: "h:2"
    tcp_keepalive: 0         # explicitly disabled
```

## Rule fields

| Field | Required | Description |
|---|---|---|
| `name` | no | Label used in log lines. |
| `proto` | no | `tcp` (default) or `udp`. |
| `listen` | **yes** | Local bind address. `proto` + `listen` is the rule's identity for reload diffing, and must be unique. |
| `remote` | one of | A single upstream address. May itself be a comma-separated list with `#weight` suffixes. |
| `remotes` | one of | List of upstreams, each `addr` or `addr#weight`. |

Exactly one of `remote` / `remotes` must be set — setting both is a validation
error. Validation also rejects an unknown `balance`, a weight below 1 or above
1000, `reuseport < 1`, an unsupported `proto`, and duplicate `proto/listen` keys.

A bad config is rejected at startup with an error. On **reload** a bad config is
logged and the running configuration keeps serving.

## Load balancing

A rule with more than one upstream balances **new TCP connections** and **new UDP
sessions** (not individual packets) across them.

| Strategy | Behaviour | Use when |
|---|---|---|
| `weighted` (default) | Round-robin honouring `#weight`. Equal weights behave as plain round-robin. Weights are GCD-reduced (`100:300` → `1:3`). | General purpose; backends of differing capacity. |
| `least_conn` | Picks the backend with the fewest in-flight connections/sessions. | Requests with widely varying duration. |
| `iphash` | FNV-1a of the client IP → a stable backend. | Sticky/stateful backends. Same client IP always lands on the same upstream while it is healthy. |

### Passive health checking

There are no active probes. Instead:

1. A failed dial parks that backend for `fail_cooldown`.
2. The connection immediately fails over to the next healthy upstream (at most one
   attempt per upstream, so a dead pool converges instead of hammering).
3. After the cooldown the backend is retried by the next pick; a successful dial
   clears the parked state.

If every upstream is parked, the client connection is closed and the event logged.

### UDP affinity

UDP has no accept, so each distinct client address gets its own upstream socket
and is **pinned to the upstream chosen when its session opened** for the life of
that session. Sessions idle for 60s are reclaimed, freeing the socket and its
balancing slot.

## Precedence and merging

1. Built-in defaults (the table above) seed anything `defaults:` omits.
2. `defaults:` applies to every rule.
3. Per-rule keys override `defaults:` for that rule.
4. `-L` rules are **appended after** the config file's rules and always use
   built-in defaults — they cannot read `defaults:` from the file.
5. `-v` forces `log.verbose: true` regardless of the file.

## Hot reload

```bash
kill -HUP $(pgrep proxy-port)
```

Rules are diffed by identity (`proto/listen`):

| Diff | Effect |
|---|---|
| Unchanged rule | Left completely alone — **live connections are never touched**. |
| Added rule | Started. |
| Removed rule | Stops accepting, drains in-flight connections up to `drain_timeout`. |
| Changed rule (same `listen`, different settings) | Old runner stops and drains; a new one starts. |

`drain_timeout` is deliberately excluded from the "did this rule change?"
comparison — it only affects shutdown, so editing it alone will not cycle a rule.

Reload never crashes a live forwarder: a parse or validation error is logged and
the previous configuration keeps serving.

## Signals

| Signal | Behaviour |
|---|---|
| `SIGHUP` | Reload the config in place (above). |
| `SIGINT` / `SIGTERM` | Graceful shutdown: stop accepting, drain in-flight TCP connections up to `drain_timeout`, then force-close stragglers. |

## Tuning guide

**Many short-lived connections** (HTTP, Redis): raise `reuseport` toward your core
count so accepts spread across CPUs, and keep `tcp_nodelay: true`.

```yaml
defaults:
  reuseport: 4
  tcp_nodelay: true
```

**High-PPS UDP** (DNS): `reuseport > 1` gives each receive loop its own private
session map, removing shared locking from the hot path.

**Protecting the host**: set `max_connections` per rule. At the cap, newly
accepted connections are closed immediately — deliberately non-blocking, so a
flood cannot exhaust file descriptors or queue up unbounded work.

**Bulk transfers**: raise `read_buffer` / `write_buffer` (e.g. `262144`) so the
kernel has room for large in-flight windows. Leave at `0` for request/response
traffic.

**Flaky upstreams**: shorten `dial_timeout` so failover happens quickly, and tune
`fail_cooldown` to how fast your backends actually recover.

**Slow clients on shutdown**: raise `drain_timeout` if legitimate requests need
longer than 15s to finish, or lower it for faster deploys.
