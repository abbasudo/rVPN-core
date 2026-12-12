# CLAUDE.md — rVPN-core (Tamson fork)

A pinned fork used for the hub and relay transport. Default stance: minimal,
documented divergence from upstream. Most of this tree is someone else's code.

Read `TAMSON.md` for how we use it and `UPSTREAM.md` for the pin and the patch
list. Read `../tamson-vpn-core/docs/ARCHITECTURE.md` for the system context.

## State after the first server build (2026-12-12)

- The fork still carries **no source change**. It is pinned as `UPSTREAM.md`
  says and runs in 31 exits on the hub.
- Tamson builds it with `opt-level 3` through the environment
  (`tamson-server/deploy/hub/build-rvpn.sh`), because the shipped
  `opt-level = "z"` costs 2.3 to 2.9 times the CPU per megabyte. The
  profile in `rvpn/Cargo.toml` is not edited. Build any client the same
  way.
- `UPSTREAM.md` lists what was seen while testing and not changed: two
  per-flow log lines, the 256 KiB per-flow window in SOCKS mode, three
  problems in the Linux TUN client, and a slow server start in distant
  exits. Each needs the owner's decision before it becomes a patch.
- The V7 questions are answered there: upstream already has an allow-list
  of client keys that reloads while running, a SOCKS path and a TUN path
  with one inner address per session, and UDP. The TUN path allows about
  250 sessions per server.
- Clients check the server certificate against public roots with no
  override, so every exit needs a public certificate. Domain names are
  replaceable data and several may be in use at once (ARCHITECTURE D19).
- Everything found on the real machines is in
  `../tamson-server/docs/FINDINGS.md`, section 3 for rVPN. Someone new
  starts at `../tamson-server/docs/HANDOFF.md`.

## Rules of the fork

- **Pin, do not float.** `UPSTREAM.md` holds the base commit. Never merge
  upstream `main` blindly: read the diff, build and test the hub and relay,
  then move the pin in one commit that updates `UPSTREAM.md`.
- **Keep patches few, small and listed.** Every divergence is a row in
  `UPSTREAM.md` with a reason. A large patch is a signal to reconsider.
- **Prefer config to code.** rVPN is configured by TOML and keygen; patch only
  when config cannot do it.

## The patches that matter

On the hub, `rvpn-server` is the only component that sees individual users
(everything downstream is one shared WARP+PIA tunnel). So it must:

- accept only client keys the hub has admitted (`/v1/hub/admit`), each with an
  expiry the hub can extend, over a local control socket;
- know which ingress a connection arrived on (direct, CDN or relay) and refuse
  an ingress the admission record does not list;
- apply a per-session token-bucket rate cap from the admission record;
- hold a per-session byte and time budget (the quota lease) and stop the
  session when it is spent, unless a new lease has arrived;
- accept a teardown signal for a session;
- push `(sid, seq, bytes, seconds)` reports to the hub's `usage` service over
  a local Unix socket and ask for the next lease when three quarters of the
  current one is used.

Answer the V7 questions in `UPSTREAM.md` before writing any of this: if
upstream gives each session an inner address on a TUN device, the rate cap
and counters belong in the kernel (per-address classes and counters in the
exit namespace) and only admission, the ingress tag and teardown stay in the
fork.

Sessions are known only by an opaque `sid`. Never put an account id, device
key, client address, or destination into rVPN state or logs.

Do not patch out the stealth transport (TLS mimicry, decoy site, padding) for
convenience; those properties are the reason we use rVPN.

## Scope and testing

- Build `rvpn-server` for the hub and whatever client piece the relay needs.
  The commercial license permits linking into the app, but we keep rVPN to
  infrastructure we operate; adding it to the app build is a deliberate
  decision, not a default.
- Load-test `rvpn-server` under realistic concurrency before production; its
  capacity is unknown and is a named bottleneck (V8). Check that the transport
  works through a CDN before relying on the `cdn` entry (V11).

## Logging

The upstream dashboard must obey the project rule: no per-user, no destination,
no identifying data; aggregates only; bound to localhost. Patch it down to
that. The per-session counters feed `usage` as billing deltas, not log lines,
and carry only `sid`.

## License discipline

- Used under the commercial license (D3); keep `LICENSE` and NOTICE intact.
- If the license lapses, the code reverts to AGPL and its linking constraints
  return. Flag any work that assumes the commercial terms before the license is
  confirmed in `UPSTREAM.md`.

## Infra hygiene

- No hostnames, addresses or keys in source or binaries; they come from runtime
  config so a censor cannot pull a list from a binary. This is about the
  infrastructure, not the authors (D10).
- Strip release builds.

## Stop and ask before

- Moving the upstream pin.
- Any patch that weakens the stealth transport.
- Building rVPN into a distributed client artifact.
- Exposing the dashboard beyond localhost or with more than aggregates.
- Relying on commercial-license terms before the license is confirmed.
