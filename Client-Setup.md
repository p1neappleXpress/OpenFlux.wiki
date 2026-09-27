# OpenFlux Client Setup Guide

English | Русский (see [Client-Setup-ru](Client-Setup-ru))

This guide covers connecting **as a client** to an exit node you already
have (see the exit-node guides linked from [Home](Home) if you need to set
one up first). You need a document URL / token for whichever transport the
exit node uses.

## Which inbound mode should I use?

| Platform | Recommended | Why |
|----------|-------------|-----|
| macOS | `--inbound=tun` (default) | Full system tunnel, no SOCKS5 setup in each app |
| Windows | `--inbound=tun` (needs Wintun + administrator) | Full system tunnel, same behavior as macOS |
| Windows (no admin) | `--inbound=socks5` (default) | Works without elevation, point apps at the proxy |
| Linux | `--inbound=socks5` (default) | No native full-tunnel client yet on Linux |
| Android | [OpenFluxAndroid](https://github.com/p1neappleXpress/OpenFluxAndroid) or [OpenFlux-Android](https://github.com/damnurmum/OpenFlux-Android/releases/latest) | Prebuilt APK, system VPN or local SOCKS5 |
| iOS | [TestFlight beta](https://testflight.apple.com/join/BwnAcdus) | System VPN via Network Extension |

## macOS — full tunnel (utun)

```
sudo ./openflux --role=client --inbound=tun \
    --transport=yandex \
    --url="YOUR_DOCUMENT_URL"
```

- Requires `sudo`.
- Creates a utun interface, watches its own sockets so the transport's own
  traffic doesn't loop into the tunnel, then takes the default route.
- All traffic except the transport's own connection goes through the
  tunnel. No SOCKS5 needed, no per-app configuration.
- First connection may take up to ~5 minutes.

## Windows — full tunnel (Wintun)

```
.\openflux.exe --role=client --inbound=tun ^
    --transport=yandex ^
    --url="YOUR_DOCUMENT_URL"
```

- Needs **administrator** (right-click the terminal → "Run as
  administrator", or the shortcut → Properties → Advanced → Run as
  administrator).
- Needs `wintun.dll` next to `openflux.exe` (or somewhere on `PATH`). Get it
  from the [Wintun project](https://www.wintun.net/) — pick the DLL matching
  your Windows architecture (almost always `amd64`).
- Same full-tunnel behavior as macOS: the core's own sockets are bound to
  your real network interface so the transport's traffic never loops back
  into the tunnel, IPv6 is routed into the adapter and dropped (so programs
  fall back to IPv4 instead of leaking around the tunnel), and the routes
  only exist as long as the adapter does — closing OpenFlux cleans them up.
- If you don't want to run as administrator, use `--inbound=socks5` instead
  (see below) — it's the default on Windows for exactly this reason.

## Any platform — SOCKS5 (no admin needed)

```
./openflux --role=client --inbound=socks5 \
    --transport=yandex \
    --url="YOUR_DOCUMENT_URL" \
    --socks5=:1080
```

Point your browser or app at `127.0.0.1:1080` as a SOCKS5 proxy. This is
the default inbound mode everywhere except macOS. Apps that support the
SOCKS5 `UDP ASSOCIATE` command get UDP too.

If you'd rather have an HTTP proxy instead of (or alongside) SOCKS5, add
`--http-proxy=127.0.0.1:8080` — useful for a system proxy setting that only
understands HTTP.

## Picking a transport

Match `--transport` (and its URL/credentials) to whatever the exit node you're
connecting to actually runs:

| `--transport` | Needs |
|---|---|
| `yandex` | Public Yandex.Docs URL |
| `vyandex` | Yandex.Volga document URL (optionally `--yandex-cookies-file=cookies.txt` for a logged-in session) |
| `boards` | Yandex Board URL |
| `oneme` | `--maxToken` and `--maxUid` (MAX/VK account) |
| `cupsonline` | The base64 room list the exit printed at startup |
| `mailru` | Public Mail.ru cloud link |
| `direct` | Only inside a multi-transport session — see the README's [Multi-transport sessions](https://github.com/p1neappleXpress/OpenFlux#multi-transport-sessions) |

## Troubleshooting

- **Nothing happens for a while** — first connections to some transports
  (especially `yandex`) can take a few minutes. Give it time before
  assuming it's broken.
- **`client and exit must use the same transport AND the same codec`** —
  the default codec is `batched` (zstd). If either side is an older build,
  add `--codec=legacy` to *both* sides.
- **Windows: "wintun.dll not found" or similar** — the DLL must sit next to
  `openflux.exe`, not just anywhere on disk. Double-check the architecture
  matches your Windows install.
- **Windows: UAC doesn't prompt / tun silently fails** — you likely didn't
  actually launch the terminal elevated. Confirm the terminal's title bar
  says "Administrator".
- For exit-node-side issues (captchas, systemd, iptables), see the
  exit-node guide for your exit's platform, linked from [Home](Home).
