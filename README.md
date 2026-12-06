# @image72/tailscale

A Tailscale node in pure JS, extracted from [unkernel](https://github.com/pithings/unkernel).
**Packet-level, relay-only, tiny** — built for browsers, but also runs
directly in Node.js and any V8 isolate.

- **Pure JS / TS, no dependencies.** No Go runtime, no wasm blob. ~80 KB
  gzipped, vs `@tailscale/connect`'s 27 MB `main.wasm`.
- **Packet-level.** You get raw IPv4 packets (`onPacket` / `sendPacket`), so
  you can route a whole OS's traffic, not just one app's `fetch`/`ssh`.
- **Relay-only by design.** Every datagram goes through DERP over WebSockets.
  Browsers have no UDP, so this is the *correct* transport there, not a
  fallback — and it keeps the client small.

## What it is — and what it is not

This is a **user-space Tailscale node**, not a VPN client replacement.
It speaks the real protocols (WireGuard, the `ts2021` control session,
DERP) and exposes a raw IPv4 packet interface, so *any* network stack —
a browser page, a Worker, a whole Linux guest — can attach and become a
tailnet node.

**Good fit:**

- Browser / Node / Worker apps that need tailnet connectivity without
  ports, privileges or UDP
- Web shells and SSH into tailnet machines (see the demos)
- Embedding into a virtual network stack — a guest OS behind
  `NetTunnel` runs ordinary TCP/UDP apps without knowing it is in a
  browser

**Wrong fit:**

- Bulk transfer or real-time UDP (everything is relayed; latency is
  `you ↔ DERP ↔ peer`, and throughput is capped by the relay)
- Anything needing IPv6 (parsed, then dropped — IPv4 only)
- High-security deployments until the crypto work in
  [TECH.md](TECH.md) (RFC vectors, differential tests) is done

## Why not `@tailscale/connect`?

`@tailscale/connect` is Tailscale's official client, compiled from Go to a
27 MB wasm module. In a browser it has no UDP, exposes only app-level APIs
(SSH, `fetch`, a terminal), and its download/compile cost shows up as a
visible "loading" pause. This package is the same Tailscale protocols
(WireGuard, the control plane's Noise + HTTP/2, DERP, Disco) reimplemented in
dependency-free TypeScript, exposing the packet interface a network stack
needs.

| | `@tailscale/connect` | this package |
| --- | --- | --- |
| Size (transfer) | ~3.7 MB zstd | ~80 KB gzip |
| Runtime | 27 MB Go→wasm | plain JS, no build |
| API | app-level (`ssh`, `fetch`, terminal) | **packet-level** (`onPacket`/`sendPacket`) |
| UDP direct | needs UDP (absent in browsers) | relay-only (DERP/WebSocket) |

Both can be true: `@tailscale/connect` is the audited, full-featured
client; this package is the small, embeddable one whose interesting
property is the packet interface, not the size alone.

## Runtime support

`@image72/tailscale` runs directly in both environments, with no Node-only
built-ins, native addons, Go runtime or wasm blob:

| Runtime | Minimum | Notes |
| --- | --- | --- |
| Modern browser | current Chrome, Edge, Firefox or Safari | Uses WebSocket, `fetch`, `crypto.getRandomValues`, `TextEncoder`/`TextDecoder`; DERP is WebSocket-only |
| Node.js | **24 or newer (minimum v24)** | Same Web-standard globals; used by the unit tests and CLI tools |

The browser demo in `demo/` is browser-only because it uses DOM and WTerm, but
the `@image72/tailscale` package itself has no DOM dependency and imports the
same way in a browser bundle and in Node.js 24+.

## Capabilities

| Layer | Provided | Not provided |
| --- | --- | --- |
| **L3 packets** | raw IPv4 `sendPacket`/`onPacket`, `ts.ping()` (ICMP with RTT) | IPv6 (parsed, then dropped) |
| **TCP** | `TailscaleTcpStream`: SYN/MSS, cumulative ACKs, send window, go-back-n retransmit, FIN/RST, ACK backpressure | server mode, SACK, window scaling, congestion control — fine for interactive sessions, not bulk transfer (details in [TECH.md](TECH.md)) |
| **UDP** | passes the ACL filter (flow-tracked) | no socket API — parse it yourself from `onPacket` |
| **WireGuard** | full state machine: Noise IK handshake, cookies (mac1/mac2), replay window, rekey, keepalives, injectable clock | nothing missing for the relay path |
| **Transport** | DERP protocol v2 over WebSocket (all frames), home-region probing, per-peer fan-out, bounded buffers | direct UDP, hole-punching (by design — browsers have no UDP) |
| **Control** | `ts2021` map session over Noise IK + hand-rolled HTTP/2/HPACK, login (pre-auth key or interactive), ephemeral nodes, ACL tags, key rotation | the wider Tailscale REST API |
| **Crypto** | chacha20-poly1305, xchacha20, blake2s+hmac, x25519, NaCl box — pure TS, no WebCrypto in the data path | independent audit — weigh this for production use ([TECH.md](TECH.md)) |
| **DNS** | MagicDNS (full + short names), NXDOMAIN for unknown tailnet names, exit-DNS forwarding | caching resolver, DNSSEC |
| **Routing** | peer addresses, subnet routes (`acceptRoutes`), exit-node selection with fail-closed semantics | policy routing, IPv6 routes |
| **ACL** | Tailscale's inbound packet filter semantics for the IPv4 subset | IPv6 rules, capability grants |

The full engineering analysis — protocol deep-dive, TCP limitations,
security posture and roadmap — lives in [TECH.md](TECH.md).

## Install

```sh
npm install @image72/tailscale --registry=https://npm.pkg.github.com
```

GitHub Packages serves this package under the `@image72` scope. Add a
`.npmrc` in your project:

```
@image72:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN
```

The token needs the `read:packages` scope.

For SSH over the tunnel, install the separate `ssh-rs` engine directly from
GitHub: `github:image72/ssh-rs` (see [Browser demo](#browser-demo) for the
install command and import).

See [Runtime support](#runtime-support) for the minimum browser and Node.js
versions. TypeScript source is shipped and consumed directly
(`allowImportingTsExtensions`); bundle it with your app's toolchain.

## Usage

```ts
import { TailscaleClient } from "@image72/tailscale";

const ts = new TailscaleClient({
  hostname: "my-node",
  authKey: process.env.TS_AUTHKEY,      // or omit for interactive login
  onState: (s) => save(s),              // persist node keys across runs
});

ts.onPacket = (ip) => {                 // IPv4 packets for this node
  // feed your network stack
};
ts.start();
await ts.ready();
// ts.sendPacket(ipPacket) to send; ts.addresses[0] is this node's 100.x
const rtt = await ts.ping("100.64.1.2"); // ICMP echo through the tunnel
```

Events (`onEvent`) report login URLs, state changes, netmap updates, DERP
region selection, and errors. See `src/client.ts` for the full surface.

### SSH in the browser

Install the Tailscale client, the SSH engine from GitHub and a terminal:

```sh
npm install @image72/tailscale github:image72/ssh-rs @wterm/dom
```

`ssh-rs` is imported as `ssh-rs`; the GitHub source only changes where npm
installs it from. The bundler must copy or emit `ssh_bg.wasm` next to the page.

```ts
import { TailscaleClient } from "@image72/tailscale";
import { TailscaleTcpStream } from "@image72/tailscale/tcp";
import { parseIPv4, parseTCP } from "@image72/tailscale/packet";
import { WTerm } from "@wterm/dom";
import "@wterm/dom/css";
import { connectSshRust } from "ssh-rs";

const termEl = document.querySelector<HTMLElement>("#term");
if (!termEl) throw new Error("missing #term");
const term = new WTerm(termEl, { scrollbackLines: 2000 });
await term.init();
term.fit();

let stream: TailscaleTcpStream | undefined;
const ts = new TailscaleClient({
  hostname: "browser-ssh",
  authKey: "tskey-…",
  onPacket(ip) {
    const p = parseIPv4(ip);
    if (p?.proto !== 6) return;             // TCP only
    const seg = parseTCP(p.payload);
    if (seg) stream?.handle(seg);           // feed the SSH byte stream
  },
});
ts.start();
await ts.ready();

const peer = ts.status().peers.find((p) => p.name.includes("my-server"));
const host = peer?.addresses.find((a) => a.startsWith("100."));
if (!host) throw new Error("peer not found");

stream = new TailscaleTcpStream(ts, host, 22);
await stream.open();

const session = await connectSshRust({
  tcp: stream,
  username: "me",
  password: "…",                           // or privateKey
  connectTimeoutMs: 15_000,
  onHostKey: (fingerprint, algorithm) => window.confirm(`Trust ${fingerprint}?`),
  onData: (bytes) => term.write(bytes),
  onDone: () => term.write("\r\n[disconnected]\r\n"),
});
term.onData = (data) => session.write(data);
term.onResize = (cols, rows) => session.resize(rows, cols);
term.focus();
```

`onHostKey` is synchronous by design; `confirm()` works, an `await` does not.
`await session.close()` sends SSH EOF/Close and resolves after the channel
has closed and the Tailscale TCP stream is torn down.

### Headscale

Point `controlURL` at your headscale `server_url` and pass
`controlPublicKey` (its `GET /key`, since browsers can't fetch it cross-origin):

```ts
new TailscaleClient({
  controlURL: "https://headscale.example.com",
  controlPublicKey: "mkey:...",
  authKey: "...", hostname: "node",
});
```


## Browser demo

A single-page demo (login, peers, DERP status, ICMP ping through the tunnel,
and an SSH terminal) lives in `demo/`. It is a real browser app: no Node APIs.
The page bundles to ~583 KB; SSH is Rust's `russh` compiled to wasm with
`wasm-bindgen` (1.85 MB, Brotli 395 KB), served with `Content-Encoding` by
`demo/serve.mjs`. The demo consumes four package entry points:
`@image72/tailscale` for the client, `@image72/tailscale/packet` for IPv4 /
ICMP / TCP helpers, `@image72/tailscale/tcp` for the TCP byte stream, and
`ssh-rs` (<https://github.com/image72/ssh-rs>) for the Rust SSH engine.

```sh
npm install            # esbuild + @wterm/dom (dev only)
npm run demo           # Rust SSH wasm + esbuild, serves http://localhost:8788/
```

The SSH engine is published from GitHub and can be installed directly by URL;
the npm package name is still `ssh-rs`:

```sh
npm install github:image72/ssh-rs
```

```js
import { connectSshRust } from "ssh-rs";
```

The demo build copies the wasm from the engine's standalone checkout at
`/Users/image72/projects/ssh-rs` (`npm run demo:ssh` runs its build script);
standalone installs use `npm install github:image72/ssh-rs` and import
`"ssh-rs"` exactly as above.

Enter a Tailscale auth key (or leave it empty and open the printed login URL),
then click **ping** on a peer. The demo calls `ts.ping(addr)` (ICMP echo
through the tunnel, reply matched inside the client); the raw packet path it
wraps is `sendPacket` + `onPacket`, the same one a guest network stack uses.

Click **ssh** on a peer to open a terminal. The demo carries TCP over the
tunnel (`@image72/tailscale/tcp`) and hands it to the Rust SSH engine
(`ssh-rs`, built from the engine's own repository) as a byte stream;
authentication supports a password, a pasted private key and an optional key
passphrase. The SSH
host key is never accepted silently: the first connection shows its SHA-256
fingerprint, and only a confirmed key is remembered in `localStorage`.
`npm run demo:ssh` verifies the prebuilt wasm that the `ssh-rs` dev
dependency ships (it is a normal npm install — no Rust toolchain needed);
rebuilding the engine from source lives in the ssh-rs repository
(<https://github.com/image72/ssh-rs>), which documents the engine's
two-level API, host-key flow, authentication order and limitations.
See `demo/README.md` for the full build/run/test walkthrough.

## Design notes

- **DERP home region**: the nearest region is probed at startup; peers send
  to the node's home region. Datagrams to a peer go to *its* home region,
  connected on demand.
- **MagicDNS**: the netmap's names resolve; single labels and the tailnet's
  domains are answered (NXDOMAIN) rather than leaked.
- **No endpoint advertisement**: peers always reach this node through DERP.

## Development

```sh
npm test          # node --test (unit tests; headscale integration skips if absent)
npm run typecheck
```

## License

MIT. Derived from unkernel (MIT for JS). See LICENSE.
