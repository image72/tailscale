# Technical analysis

An engineering deep-dive into what this package implements, the
deliberate trade-offs, the known gaps, and the security posture. Every
claim below is checked against the source; line references use the
current `src/` layout.

## What it is

`@image72/tailscale` is a **user-space Tailscale node** in pure
TypeScript (~8.5k lines, zero runtime dependencies): a full WireGuard
implementation, the Tailscale control protocol (Noise IK + HTTP/2 +
HPACK over WebSocket), DERP relaying, peer routing, ACLs, MagicDNS and
exit nodes — all feeding a raw IPv4 packet interface
(`onPacket`/`sendPacket`).

The point of the packet interface is not SSH or `fetch` wrappers: it is
that **any IP network stack can attach**. A browser page, a Node
process, a Worker isolate, or a whole Linux guest (via unkernel's
`NetTunnel`) sees one ordinary network interface, and does not need to
know it is inside a browser or on a tailnet.

## Protocol architecture

| Plane | Modules | What it does |
| --- | --- | --- |
| Control | `control.ts`, `control-noise.ts`, `control-netmap.ts`, `control-types.ts`, `h2.ts`, `control-hpack.ts` | Node registration, key management, the `ts2021` map session over Noise IK and a hand-rolled HTTP/2 subset, netmap incremental updates, DERP map, DNS and ACL configuration |
| Data | `wireguard.ts`, `crypto.ts`, `derp.ts`, `peers.ts`, `filter.ts` | WireGuard state machine, crypto primitives, DERP relaying, peer/route table, inbound packet filter |
| Packet API | `client.ts`, `packet.ts` | IPv4 send/receive, ICMP ping, MagicDNS, exit nodes, the `NetTunnel` contract |
| TCP adapter | `tcp-stream.ts` | One reliable TCP client connection over the packet API |

## Capability matrix

Layer by layer, with the source file that owns each piece:

| Layer | Provided | Not provided | Where |
| --- | --- | --- | --- |
| **L3 packets** | raw IPv4 send/receive (`sendPacket`/`onPacket`) | IPv6 (parsed, then dropped) | `client.ts` |
| **ICMP** | echo request/reply, `ts.ping()` with RTT, inbound ping answering | traceroute/TTL semantics | `client.ts`, `packet.ts` |
| **TCP** | one reliable client stream: SYN/MSS, cumulative ACKs, send window, retransmit (go-back-n), FIN/RST teardown | listener/server mode, congestion control beyond go-back-n, out-of-order receive (drops and waits for peer retransmit) | `tcp-stream.ts` |
| **UDP** | passes the ACL filter (flow-tracked, 512 flows) | **no socket API** — parse it yourself from `onPacket` | `filter.ts` |
| **WireGuard** | full noise-protocol handshake (initiator+responder, cookie/mac2 under load), wireguard-go timer set (retransmit with jitter, passive keepalive, rekey, zero-key after 3 min), replay window, persistent keepalive | multi-device roaming beyond the netmap's endpoints (relay-only anyway) | `wireguard.ts` |
| **Transport** | DERP relaying over **WebSocket** (protocol v2, all frames incl. peer-present/forward/watch), home-region probing (nearest wins within 250 ms), per-peer home-region fan-out, 4 MiB bounded send buffer | direct UDP connections, hole-punching — `CallMeMaybe` is deliberately ignored (browsers have no UDP) | `derp.ts`, `client.ts` |
| **Control plane** | login (pre-auth key or interactive URL), netmap long-poll over **Noise IK + hand-rolled HTTP/2 + HPACK**, node-key expiry rotation, ephemeral registration, ACL tags, machine auth flow | Tailscale's full control API (only the map session) | `control*.ts`, `h2.ts` |
| **Crypto** | chacha20-poly1305, xchacha20-poly1305, blake2s (+hmac), x25519 — hand-implemented against the specs | AES-GCM (WireGuard doesn't need it), post-quantum | `crypto.ts` |
| **DNS** | MagicDNS resolution (full + short names), NXDOMAIN for unknown tailnet names, exit-node DNS forwarding | caching resolver, DNSSEC | `client.ts`, `peers.ts` |
| **Routing** | peer addresses, subnet routes (`acceptRoutes`, off by default like tailscaled on Linux), exit-node selection (by name/short name/100.x) with fail-closed semantics | policy routing, IPv6 routes | `peers.ts`, `client.ts` |
| **ACL** | netmap packet filter (tailscale's own rules: proto/port/flow direction), 512 UDP flow table, last-drop reporting | headscale ACL evaluation (control sends the compiled filter) | `filter.ts` |
| **Guest OS** | configure a Linux guest's `tailscale0` (dummy interface + address + routes) over a host `exec` callback, idempotent scripts, 45 s timeout | anything Windows/macOS | `guest.ts` |
| **Stats** | per-peer rx/tx bytes, packet counters (tx/rx/no-route/filtered/derp-dropped), disco pongs, TSMP pongs, ICMP echo replies, last dropped packet | historical graphs | `client.ts`, `filter.ts` |

**What this package is not**: not a Wisp client/server (it only reserves
Wisp's address ranges in `DEFAULT_RESERVED` so it can coexist with
unkernel's NetStack); not a full network stack (you bring the IP stack —
a Linux guest, lwIP, or the `TailscaleTcpStream` helper); not a Tailscale
subnet router for other machines (it routes only its own traffic).

### Transport reality check

Every datagram rides a WebSocket. That means:

- Works anywhere WebSockets work — browser, Node 24+, Workers, any V8
  isolate — with no ports opened and no privileges.
- Latency is `you ↔ DERP ↔ peer`; there is no direct path even if the
  peer is on the same LAN. For SSH, ping and light TCP this is
  imperceptible; for high-throughput UDP apps it is the wrong tool.
- A DERP outage is a connectivity outage (fail closed, like tailscaled
  without any direct path).

### Control plane

Not a REST wrapper: the client speaks the same `ts2021` protocol as
tailscaled. `ControlState` holds the machine/node/disco private keys
and the authorization state; the caller persists it (`onState`), which
makes the node's identity survive reloads. Key rotation on expiry is
automatic (`control.ts`: "node key expired, rotating"). The
`CAPABILITY_VERSION` (130, `control.ts`) is what this build claims to
control — upstream evolves it, so control-plane compatibility needs a
real-server test harness, not only mocks.

`h2.ts` is a **minimal** HTTP/2 client: SETTINGS, bidirectional flow
control, multiplexing, streaming bodies, PING, GOAWAY, RST_STREAM. No
server push, priority or upgrade. That subset is enough for the map
session; it is not a general-purpose h2 library.

### Data plane: WireGuard

`wireguard.ts` implements the protocol state machine itself, not a
wrapper:

- `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s` handshake (initiator and
  responder), MAC1/MAC2 + cookie replies under load.
- Previous/current/next keypairs, 4096-message replay window,
  reject-after-time, rekey, passive and persistent keepalives.
- A fully injectable clock for deterministic timer tests.
- Transport-agnostic core: `send(peer, datagram)` /
  `onPacket(peer, ip)` — WireGuard does not know whether the datagrams
  ride WebSocket/DERP or anything else.

### DERP: the browser-critical piece

The client **deliberately** never attempts direct UDP:

- No endpoint advertisement, no STUN/NAT traversal; disco `CallMeMaybe`
  is parsed but ignored (browsers have no UDP).
- Every WireGuard datagram is relayed through DERP over WebSocket
  (protocol v2: all frames, including peer-present, forward and watch).
- The home DERP region is probed at startup — nearest to answer within
  250 ms wins — and datagrams to a peer go to *its* home region,
  connected on demand. Up to 64 datagrams queue during login; the send
  path drops into a bounded 4 MiB buffer (`derpDropped` counts
  overflow).

This is what makes the browser a real tailnet node with only WebSockets
available; the cost is relay-only latency and throughput (below).

### Packet filter

`filter.ts` implements Tailscale's inbound ACL semantics for the IPv4
subset this package routes: TCP SYN vs established-connection replies,
UDP/SCTP reply-to-outbound-flow (LRU flow table, 512 entries, 5-minute
expiry), ICMP echo replies and errors, TSMP, fragments. IPv6 rules and
capability grants are out of scope (control compiles the rules; the
client evaluates what arrives).

### Guest OS integration (`guest.ts`)

unkernel-specific and kept behind the `GuestExec` interface: idempotent
shell scripts configure a `tailscale0` dummy interface (address +
routes via the NetStack gateway) in the guest, with a 45 s timeout and
status reporting. Everything else in the package is host-agnostic.

## The TCP adapter: scope and limits

`tcp-stream.ts` is a **minimal, SSH-oriented TCP client**, not a
general TCP stack. It provides SYN/MSS negotiation, cumulative ACKs, a
send window with go-back-n retransmit, FIN/RST teardown and ACK-based
write backpressure. Known limitations (all verifiable in source):

1. **Zero-window handling is wrong** (`tcp-stream.ts:215`):
   `seg.window || this.#peerWindow` treats a peer's advertised zero
   window as "no update" and keeps sending. A real stack needs to honor
   zero windows and probe (persist timer).
2. **No receive reordering**: out-of-order segments are dropped; the
   peer retransmits. Fine for SSH, lossy for bulk transfer.
3. **`write()` is serial-only**: concurrent calls overwrite the single
   `#waiter`. Callers must `await` each write.
4. **ISN and ephemeral ports use `Math.random()`** — TCP state randoms
   should come from `crypto.getRandomValues`.
5. **No congestion control** beyond go-back-n, no SACK, no window
   scaling; MSS 1220 / window 65535 fit the 1280-byte tunnel MTU, not
   high-throughput paths.

Treat it as "reliable byte stream good enough for interactive
sessions", and use a real network stack (a guest OS, lwIP, …) on the
packet interface when you need more.

## Security posture

### Crypto: hand-rolled, spec-bound

`crypto.ts` implements chacha20-poly1305, xchacha20-poly1305, blake2s
(+ HMAC), x25519 (constant-time Montgomery ladder, 16×16-bit limbs, no
BigInt) and NaCl box — no WebCrypto in the data path (async per-packet
calls and cross-runtime inconsistencies), no wasm, no dependencies.

**The WireGuard protocol is audited; this TypeScript implementation is
not.** A JIT/runtime cannot guarantee constant-time execution the way a
reviewed native implementation can. Recommended work before treating
this as production-grade security:

1. RFC test vectors: RFC 7748 (X25519), RFC 8439 (chacha20-poly1305),
   RFC 7693 (BLAKE2s), NaCl box compatibility.
2. Differential interop against wireguard-go/Tailscale: same inputs →
   same protocol outputs, handshake failure and replay-rejection
   behavior.
3. State-machine edge tests: duplicate handshakes, reorder, replay,
   rekey, long disconnect/recovery, DERP failover (the injectable clock
   in `wireguard.ts` makes these deterministic).

### Key material in the browser

`ControlState` is device identity. In a browser, prefer:

- one node per session, or `ephemeral: true` for short-lived access;
- explicit user consent before persisting state long-term;
- server-issued, short-lived auth keys — never ship a long-lived
  pre-auth key in frontend code;
- clear logout/revoke flows (`ts.logout()` expires the node key).

### Trust boundaries

DERP relays but cannot read peer traffic (WireGuard end-to-end
encryption; the DERP session itself is NaCl-boxed to the server key).
The things you must trust: the control server (Tailscale or your
headscale), DERP availability, this JS crypto implementation, the
runtime, and the caller's key persistence. The second and third are the
ones this document asks you to weigh explicitly.

## Relay-only: costs and benefits

**Benefits**: runs with WebSockets only (no ports, no privileges, no
UDP — the only viable shape in a browser); predictable egress
(WebSockets over 443); no STUN/NAT machinery to maintain.

**Costs**: every packet's path is `you ↔ DERP ↔ peer` — added RTT and a
relay bandwidth ceiling; a DERP outage is a connectivity outage; bulk
transfer and real-time UDP are the wrong workloads. This package fits
remote administration, web shells, and light access to tailnet
services.

## Integration: the `NetTunnel` contract

`types.ts` defines the host-facing interface (`ipv4`, `routesIPv4`,
`sendPacket`, `onPacket`, optional MagicDNS `resolve`, `close`) that
mirrors unkernel's `NetTunnel`. A host network stack plugs in directly:

```ts
ts.onPacket = (ip) => netStack.receivePacket(ip);
netStack.tunnel.onPacket = (ip) => ts.sendPacket(ip);
```

A Linux guest behind such a stack runs ordinary TCP/UDP applications
without knowing it is in a browser or on a tailnet; `TailscaleTcpStream`
is then unnecessary — it exists for pages that have no full stack and
still want one TCP connection (the SSH demo).

## Parser hardening (planned)

`parseIPv4`/`parseTCP` currently do minimal bounds checks (length ≥ 20
and version nibble). Before treating parsers as a security boundary
(they run on decrypted peer packets), they should validate IHL ≥ 20,
total length ≤ buffer, data-offset ranges, fragmentation, and checksums.

## Roadmap

1. **Correctness (next)**: fix TCP zero-window handling, serialize
   `write()`, harden parsers, use crypto-random ISN/ports, close-path
   tests.
2. **Crypto and compatibility**: RFC vectors, wireguard-go
   differential tests, live Tailscale/headscale control-plane matrix,
   DERP long-run recovery.
3. **Host integration**: `NetTunnel` adapter for a full guest stack,
   MagicDNS wiring, Worker isolation.
4. **Operations**: optional Node UDP transport, DERP metrics, large
   transfer and multi-peer scale tests, browser key-lifecycle story.
