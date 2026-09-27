# Writing custom transports

English | Русский (see [Custom-Transports-ru](Custom-Transports-ru))

OpenFlux transports don't have to be Go code compiled into the core
anymore. As of the [`feature/scripted-transports`](https://github.com/p1neappleXpress/OpenFlux/tree/feature/scripted-transports)
branch (not yet merged into `main`), a transport can be a **signed
JavaScript file**, loaded at runtime into its own [goja](https://github.com/dop251/goja)
interpreter (pure Go, no cgo). You write the auth flow, the wire framing,
and the reconnect policy in JS; the core supplies a host API (HTTP,
WebSocket, UDP, a real WebRTC PeerConnection, cookies, a few codecs, a
concurrency primitive) plus exactly one gate: an ed25519 signature check.
Unsigned or wrongly-signed code never runs.

This means adding a new transport no longer requires a core rebuild (or, on
Android, a new APK) — just a signed `.js` file dropped into a directory the
node reads at startup.

## Where to start

All of this lives in a separate SDK repo, kept in sync with the runtime:

**[p1neappleXpress/OpenFluxSDK](https://github.com/p1neappleXpress/OpenFluxSDK)**

- `docs/01-overview.md` through `docs/06-lessons-learned.md` — architecture,
  a full walkthrough of writing one, the complete host API reference, the
  signing/packaging model, testing/load-testing, and real bugs found while
  building the first seven transports this way (also available in
  [Russian](https://github.com/p1neappleXpress/OpenFluxSDK/tree/main/docs/ru)).
- `templates/template.js` — the canonical starting point.
- `examples/echo-transport.js` — the smallest possible working transport,
  for seeing the contract run end to end before porting a real protocol.
- `bin/` — prebuilt `scriptsign`/`scripttest`/`scriptbundle` binaries for
  macOS/Linux/Windows, so you don't need to clone this entire repo just to
  sign or test a script.

## Why script transports at all

- **No recompile per transport.** A transport is data (a signed file), not
  a build artifact.
- **The signature is the entire security boundary.** There's no capability
  sandbox beyond it — deliberately, so a transport author has full room to
  faithfully implement whatever a real protocol actually does.
- **Proven against live infrastructure**, not mocks — see the
  `feature/scripted-transports` branch's own `CHANGELOG.md` for exact
  verification status per transport (throughput numbers, known limitations,
  what's still open).

## Status

Not merged into `main` yet — treat it as a working preview. Once a scripted
transport's happy path is proven against real infrastructure, the project's
convention is to remove the native Go equivalent from the core (already done
for a few transports on that branch).
