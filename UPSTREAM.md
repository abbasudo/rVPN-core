# Upstream tracking

## Base

- Upstream: https://github.com/PDG-Global/rVPN-core
- Pinned commit: `b498ba31fe963aebc49871d8504d6166c91535fb` (upstream `main` at the time of the fork; workspace version 1.4.0; committed 2026-12-10)
- Pinned at: 2026-12-12
- Commercial license: the owner confirmed on 2026-12-15 that Tamson has
  permission to use rVPN, the apps included. `TODO: the license's reference and
  date, for the record`

Never merge upstream `main` blindly. To update the pin: read the upstream diff,
build and test the hub and relay against it, then move the pin in one commit
that updates this file.

## What upstream already does (assumption V7)

Answered from the code at the pinned commit on 2026-12-12. File names are
under `rvpn/crates/rvpn-server/src/` unless a crate is named.

| Question | Answer |
|----------|--------|
| Can the server restrict clients to a set of public keys? Can the set change while it runs? | **Yes to both.** `admission.rs` is a deny-by-default allow-list of client identity keys, stored as SHA-256 fingerprints in a JSON file (`[server.admission]`, off by default). `mode = "enforce"` refuses unknown keys; `"learn"` admits and records them. The check runs after the client proves it holds the key, on every handler. The file is re-read on each handshake and every 2 s, with no restart, and a revoked key's live sessions are dropped. Keys are edited with `rvpn-server clients approve\|revoke\|list\|pending\|mode`, which write the file under a lock. What it lacks for Tamson: an expiry per key, a list of allowed ingresses, a rate cap, a quota, and a control socket (it is file edits only). |
| Does it open sockets per client stream, or forward client packets through a TUN device with NAT? | **Both; the client picks by WebSocket path.** `<ws>/mux` (the client's SOCKS5 mode) and the plain `<ws>` path open one socket per flow from `rvpn-server` itself (`handler.rs`). `<ws>/tun` (the client's TUN mode, and the mobile apps) writes raw IPv4 packets to one shared TUN device (`tun_server.rs`, `[server.tun] enabled = true`); the kernel routes them. Each session gets its own inner address from a pool that is at most a /24, so at most about 250 sessions per `rvpn-server`. The lease follows the client identity and is sticky for an hour. In TUN mode the server installs its own `iptables` chains (`RVPN_INPUT`, `RVPN_FORWARD`, `RVPN_NAT` with MASQUERADE) and refuses to start unless `net.ipv4.ip_forward` is 1. It does not clamp MSS. |
| Does it carry UDP? | **Yes.** TUN mode carries any IPv4 packet. The mux path has UDP frames (`UdpInit`, `UdpData`) and a per-flow UDP relay with a 60 s idle timeout. TUN mode drops IPv6 (`egress.rs`, `permitted_tun_destination`); there is no IPv6 pool. |
| Does it keep per-client byte counts anywhere? | **No.** The server has no counters, no metrics endpoint and no usage record of any kind. Byte counts exist only in the client (`rvpn-client/src/metrics.rs`). |
| Can it listen on more than one address or port and tell which one a client used? | **No.** One `bind_address`, plus an optional plain-HTTP port that only redirects. Every handler does receive the peer address of the TCP connection, so an ingress can be told apart by the source address the front connects from. |
| What does the dashboard expose, and on which address? | **The server has no dashboard.** The "stats dashboard" in the README belongs to `rvpn-client` (`[dashboard]`, a localhost HTTP listener, off unless enabled). Nothing to lock down on the hub. |

What else the code says that shapes the hub:

- **TLS is verified against public roots, with no override.** The desktop
  client (`rvpn-tls/src/tls_boring.rs`) checks the server certificate against
  the platform trust store; release builds on Windows ignore `SSL_CERT_FILE`.
  The mobile and rustls paths bundle Mozilla's roots. So every exit needs a
  certificate from a public CA for the name the client sends, which means a
  real domain. The server can fetch one itself (`[server.acme]`, TLS-ALPN-01
  on its own listener) or load static files.
- **The front's address looks like one client.** `[server.rate_limit]`
  (`max_connections_per_ip` 500, `max_handshakes_per_minute` 2000) is keyed by
  peer address, and behind the front every connection has the same one. Exits
  must raise both. Configuration only.
- **Refused keys are written down.** The admission pending list keeps a
  fingerprint, first and last seen times and an attempt count per refused
  key, and the audit file keeps every approve and revoke. That is a
  timestamped record about one client, which Tamson's logging rules forbid
  on disk. Until patch 1 replaces it, all three admission files live under
  `/run/tamson` (tmpfs).
- **Default logging is clean.** At `INFO` the server logs no client address,
  tunnel address, destination or DNS name (`tests/log_privacy.rs` enforces
  it). Exits never pass `-v`.
- **One live session per identity.** A second connection with the same key
  replaces the first (TUN mode).
- **Egress containment is built in.** Clients cannot reach private ranges or
  any address of the machine the server runs on (`egress.rs`, refreshed every
  60 s), so the veth to the front is not reachable from a tunnel.
- **Release profile is `opt-level = "z"`.** Sized for phones. Worth measuring
  against `3` on the hub; it can be overridden from the environment without
  a source change.
- **Ratchet v2.** A v2 server accepts v1 clients until 2027-02-01. A v2
  client refuses a v1 server.

What this decides (VERIFICATION, V7 outcomes):

- Admission exists, so until accounts are built the hub runs `enforce` with
  the test clients' keys and nothing else.
- Hub routes use the TUN path. Per-session inner addresses mean the rate cap
  and the byte counters can be kernel work in the exit namespace (traffic
  classes and counters per inner address) rather than code in the fork.
  The exit namespace needs MSS clamping of its own; NAT is the server's.
- Hub routes carry IPv4 only until upstream has an IPv6 pool.
- The relay ingress is tagged by the front's source address.

## Patches we carry

None yet. The fork is upstream's code plus three documents. The table is the
plan, resized by the answers above; nothing in it is built in phase 1.

| # | Patch | Why | Expected size after V7 | Files | Upstreamed? |
|---|-------|-----|------------------------|-------|-------------|
| 1 | Admission over a local control socket: admitted keys with expiry, allowed ingresses, rate cap, quota lease | The hub decides who may connect and for how long | Smaller: extend the existing allow-list entry and add a socket beside the file reload; replace the pending and audit files | `admission.rs`, `config.rs` | no |
| 2 | Per-session rate cap, byte and time budget, usage reports, teardown | Exact limits on hub routes; this is the only per-user point on the hub | Smaller on the TUN path: the fork only has to publish `sid` to inner address and accept a teardown; the kernel counts and shapes. Still needed in full if the mux path is offered | `tun_server.rs`, `handler.rs` | no |
| 3 | Ingress tag per connection | Relay use needs a pass or subscription and is checked per session | Small: compare the peer address with the front's relay source address | `handler.rs` | no |
| 4 | Extra build targets | Hub and relay platforms upstream does not ship | None needed so far: `x86_64-unknown-linux-gnu` builds as is | n/a | n/a |
| 5 | Dashboard on localhost with aggregates only | Privacy rules in `tamson-server/docs/OBSERVABILITY.md` | Dropped: the server has no dashboard | n/a | n/a |

A patch growing large is a signal to reconsider depending on rVPN for that
piece. Record that discussion here rather than letting the fork drift.

### Build setting that differs (not a patch)

Tamson builds `rvpn-server` and `rvpn` with
`CARGO_PROFILE_RELEASE_OPT_LEVEL=3` in the environment
(`tamson-server/deploy/hub/build-rvpn.sh`). The release profile in
`rvpn/Cargo.toml` says `opt-level = "z"` and is not edited. Measured on the
hub on 2026-12-12: `rvpn-server` 51 to 52 ms of CPU per megabyte as shipped,
17 to 24 ms with `opt-level 3`; the client 57 ms against 16 to 20 ms. The
binaries grow by about a quarter. Nothing in the protocol, the TLS
handshake, the decoy or the padding is touched by it.

### Seen while testing, not changed

None of these is applied. Each is a candidate for upstream or for a decision.

- `rvpn-server` logs two `info!` lines for every flow a client opens (flow
  numbers only). Tamson's logging rules forbid a per-connection stream.
  Today the unit's log is rate-limited instead; the fix is `debug!`.
- The per-flow credit window in SOCKS mode is a constant of 256 KiB
  (`INITIAL_FLOW_WINDOW`, `rvpn-core/src/protocol/multiplex.rs`), shared by
  client and server. From Iran a bulk transfer in SOCKS mode ran at half the
  speed of TUN mode. Both ends must change together.
- The Linux TUN client keeps its tunnel MTU at the configured 1420 when the
  server sends 1280; its kill-switch table uses `iifname == oifname`, which
  nftables 1.0.6 (Debian 12) rejects; it will not start without `resolvconf`
  or `resolvectl`.
- `rvpn-server` takes 1 to 14 s from start to listening inside Tamson's exit
  namespaces, longest in distant exits. Cause not found.

## Watch on update

- The v1.3.7 logging change and the protocol v2 upgrade path noted upstream.
- Whether upstream grows a control API or per-session hooks that would let us
  drop patches 1 to 3.
- An IPv6 pool for TUN mode.
- A way to trust a private CA or pin a certificate, which would remove the
  need for a public certificate per exit.

## Sync log

| Date | From | To | Notes |
|------|------|----|-------|
| 2026-12-12 | (fork point) | `b498ba3` | Pin recorded. The fork carries no code changes yet. Upstream `main` was 4 commits ahead that day (`c75f05d`, DNS-mode work on Android and physical-DNS hardening); not merged. |
