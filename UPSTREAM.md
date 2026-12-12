# Upstream tracking

## Base

- Upstream: https://github.com/PDG-Global/rVPN-core
- Pinned commit: `b498ba31fe963aebc49871d8504d6166c91535fb` (upstream `main` at the time of the fork; workspace version 1.4.0; committed 2026-12-10)
- Pinned at: 2026-12-12
- Commercial license: `TODO: reference and date once purchased`

Never merge upstream `main` blindly. To update the pin: read the upstream diff,
build and test the hub and relay against it, then move the pin in one commit
that updates this file.

## What upstream already does (assumption V7)

Answer these from the code at the pinned commit before writing a patch. The
answers decide how big the patches are.

| Question | Answer |
|----------|--------|
| Can the server restrict clients to a set of public keys? Can the set change while it runs? | `TODO` |
| Does it open sockets per client stream, or forward client packets through a TUN device with NAT? | `TODO` |
| Does it carry UDP? | `TODO` |
| Does it keep per-client byte counts anywhere? | `TODO` |
| Can it listen on more than one address or port and tell which one a client used? | `TODO` |
| What does the dashboard expose, and on which address? | `TODO` |

## Patches we carry

Keep this list short. Each entry: what, why, which files, and whether it has
been offered upstream.

| # | Patch | Why | Files | Upstreamed? |
|---|-------|-----|-------|-------------|
| 1 | Admission over a local control socket: admitted keys with expiry, allowed ingresses, rate cap, quota lease | The hub decides who may connect and for how long | `TODO` | no |
| 2 | Per-session rate cap, byte and time budget, usage reports, teardown | Exact limits on hub routes; this is the only per-user point on the hub | `TODO` | no |
| 3 | Ingress tag per connection | Relay use needs a pass or subscription and is checked per session | `TODO` | no |
| 4 | Extra build targets | Hub and relay platforms upstream does not ship | `TODO` | n/a |
| 5 | Dashboard on localhost with aggregates only | Privacy rules in `tamson-server/docs/OBSERVABILITY.md` | `TODO` | maybe |

A patch growing large is a signal to reconsider depending on rVPN for that
piece. Record that discussion here rather than letting the fork drift.

## Watch on update

- The v1.3.7 logging change and the protocol v2 upgrade path noted upstream.
- Whether upstream grows a control API or per-session hooks that would let us
  drop patches 1 to 3.

## Sync log

| Date | From | To | Notes |
|------|------|----|-------|
| 2026-12-12 | (fork point) | `b498ba3` | Pin recorded. The fork carries no code changes yet. Upstream `main` was 4 commits ahead that day (`c75f05d`, DNS-mode work on Android and physical-DNS hardening); not merged. |
