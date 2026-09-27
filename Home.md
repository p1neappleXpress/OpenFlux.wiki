Welcome to the OpenFlux wiki!

OpenFlux is a network stack research tool: an IPv4 TCP/UDP tunnel with
pluggable transports, a batched+zstd codec, and two exit-node backends. See
the [main README](https://github.com/p1neappleXpress/OpenFlux#readme) for
the full architecture and flag reference.

## Guides

**Setting up a client:**

- [Client Setup](Client-Setup) ([Русский](Client-Setup-ru)) — macOS/Windows
  full-tunnel mode, SOCKS5 on any platform, Android/iOS links.
- [Encryption and Captcha](Encryption-and-Captcha) ([Русский](Encryption-and-Captcha-ru))
  — the `--encryption-key-file` secret, key context, and the `direct`
  channel a session uses to get a check past the exit node.

**Deploying an exit node:**

- [Exit node — GNU/Linux](Exit-node-GNU-Linux) — VPS deployment with
  systemd, l3/l4, SSH hardening.
- [Exit node — Windows](Exit-node-win32) — Windows exit node (`l4` only for
  now).
- [Exit node — OpenWRT](Exit-node-OpenWRT)
- [Exit node — Termux (Android)](Exit-node-Termux)

**Extending OpenFlux:**

- [Writing custom transports](Custom-Transports) ([Русский](Custom-Transports-ru))
  — the scripted (JS) transport SDK: write, sign, and test a new transport
  without touching or rebuilding the core.

## Also useful

- [PROTOCOL_NEGOTIATION.md](https://github.com/p1neappleXpress/OpenFlux/blob/main/PROTOCOL_NEGOTIATION.md)
  — the authenticated session handshake, wire-level.
- [OpenFluxSDK](https://github.com/p1neappleXpress/OpenFluxSDK) — the
  transport-authoring SDK: templates, host API reference, prebuilt CLI
  binaries.
