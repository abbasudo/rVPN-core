# rVPN-core — Tamson fork

A pinned fork of [PDG-Global/rVPN-core](https://github.com/PDG-Global/rVPN-core),
used for the stealth transport between Tamson clients and the hub. This file and
`CLAUDE.md` are ours; the rest of the tree is upstream plus the patches listed
in `UPSTREAM.md`. (Named `TAMSON.md` so the upstream `README` stays intact.)

See [`../tamson-vpn-core/docs/ARCHITECTURE.md`](../tamson-vpn-core/docs/ARCHITECTURE.md)
for how this fits the whole system.

## What it is upstream

- Rust. A stealth VPN core: traffic over WebSocket on TLS 443, a browser-like
  TLS handshake on desktop, a decoy site answering plain probes, fixed-size
  padding.
- Roles: `rvpn-client`, `rvpn-server`, the `rvpn-core` library, `rvpn-mobile`
  FFI.
- No multi-hop and no control API upstream; chaining and per-user state are
  built around it.
- Young and asking for review (around 50 commits). Load-test before relying on
  it (assumption V8).

## How Tamson uses it

- On the **hub**, `rvpn-server` is the per-user entry for hub routes (`R5`,
  `R6`, `F2`). It runs inside each exit's `ns-exit` namespace; downstream is one
  shared WARP+PIA tunnel, so `rvpn-server` is the only place that sees
  individual users. That is why per-user admission, accounting and rate limits
  are patches we carry here.
- On the **relay** in Iran, rVPN's stealth transport is what the blind
  forwarder carries; the session stays end to end between the app and the hub.
- Its stealth properties (TLS mimicry, decoy site, padding) are the reason we
  use it. Do not weaken them.

## Our patches

Tracked in `UPSTREAM.md` with the pinned base commit. How large they are
depends on what upstream already does (assumption V7; the questions are in
`tamson-vpn-core/docs/VERIFICATION.md`).

1. **Admission.** `rvpn-server` accepts only client keys the hub has admitted,
   each with an expiry, the ingresses it may arrive on, a rate cap and a quota
   lease. The hub adds, extends and removes entries over a local control
   socket.
2. **Per-session limits.** A rate cap and a byte and time budget per session;
   the session stops when its lease is spent unless the hub has sent a new
   one. Usage is reported to the hub's `usage` service as
   `(sid, seq, bytes, seconds)`.
3. **Ingress tag.** Each connection is marked with the ingress it arrived on
   (direct, CDN or relay), so relay use can be refused per session.
4. Build targets the hub and relay need.
5. Dashboard locked to localhost and to aggregates only.

Sessions are known only by an opaque `sid`. If upstream forwards client
packets through a TUN device with one inner address per session, patch 2 can
be done by the kernel in the exit namespace instead, which keeps the fork
smaller.

## License

Used under rVPN's **commercial license** (D3), which lets the Tamson apps and
server stay closed. Keep `LICENSE` and the required NOTICE intact. If the
commercial license ever lapses the code reverts to AGPL, and its linking
obligations return — flag any work that assumes the commercial terms before the
license is confirmed.
