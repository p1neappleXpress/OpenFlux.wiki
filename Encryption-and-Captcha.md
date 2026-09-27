# Encryption and the direct channel for verification (captcha)

English | Русский (see [Encryption-and-Captcha-ru](Encryption-and-Captcha-ru))

This guide covers two related but independent flags: `--encryption-key-file`
(session encryption) and `--direct-listen` / `--direct-dial` (the `direct`
transport, whose main job is getting a captcha or login check past the exit
node). For transports and priorities in general, see
[PROTOCOL_NEGOTIATION.md](https://github.com/p1neappleXpress/OpenFlux/blob/main/PROTOCOL_NEGOTIATION.md)
and the README's "Multi-transport sessions" section.

## Encryption (AES-256-GCM)

```
./openflux ... --encryption-key-file=/path/to/secret.txt
```

- The same secret (a file on the node, a string in the app) is needed on
  **both sides**. At least 16 characters.
- Empty means the session runs unencrypted; behavior otherwise unchanged.
- Directional keys: client→exit and exit→client traffic use different
  derived keys, so the exit can't reconstruct key material from its half
  alone.
- **Key context.** The key is derived from the secret plus
  `--session-context`, which defaults to `--url` — the document link. The
  link in the app and `--url` (or `--yandex-url`, etc.) on the node must
  match **character for character**: an extra query parameter, different
  casing, or a truncated tail and the two sides derive different keys and
  simply fail to understand each other, with no single error pointing at
  why.
- Encryption doesn't currently work with `cupsonline`: the node derives its
  key from a different `--url` (`cupsonline` has none — only a room list),
  so the context can never match.

## The `direct` channel for a check on the exit

A check (captcha, a login wall) can't be passed while sitting on the
document — the document is exactly the carrier that's unavailable at that
moment. So the app opens its built-in browser routed **through the tunnel
and the exit node** — that is, from the node's real address — passes the
check there, and hands the resulting cookies back to the stuck transport.
See "Checks on the exit" in
[PROTOCOL_NEGOTIATION.md](https://github.com/p1neappleXpress/OpenFlux/blob/main/PROTOCOL_NEGOTIATION.md#checks-on-the-exit)
for the wire-level detail.

For that to work, the session needs a **live parallel channel** — the
`direct` transport, a plain TCP connection straight to the node alongside
the document. It only exists inside a multi-transport session
(`--negotiate` + `--transports=...`); it has no standalone mode.

Exit:

```
./openflux --role=exit --mode=l3 --negotiate \
    --transports=yandex:100,direct:50 --direct-listen=0.0.0.0:8445 \
    --encryption-key-file=secret.txt --url="YOUR_YANDEX_DOC_URL"
```

Client:

```
./openflux --role=client --inbound=socks5 --negotiate \
    --transports=yandex:100,direct:50 --direct-dial=EXIT_IP:8445 \
    --encryption-key-file=secret.txt --url="YOUR_YANDEX_DOC_URL"
```

What to put in each field:

- **Node address** (`node address, e.g. 1.2.3.4:9443`) — the exit's public
  IP and the port it binds with `--direct-listen`. Any port works, as long
  as it's open in the VPS firewall and free. From a live test:
  `194.36.177.238:8445`.
- **Direct channel key** — `direct` requires `--encryption-key-file` to
  start at all (the exit refuses to bring the transport up without one) and
  uses the same secret as the rest of the session. There is no separate,
  independent key for `direct` in the core today — put the same secret you
  used in the encryption field above.
- `direct`'s priority is usually lower than the main transport: it
  shouldn't pull ordinary traffic onto itself, but it needs to stay alive
  so the control message about a pending check can reach the client while
  the document is still stuck.

The same thing as a `.conf` file:

```
[Interface]
Role = client
Inbound = socks5
EncryptionKeyFile = secret.txt
URL = YOUR_YANDEX_DOC_URL

[Transport "direct"]
Priority = 50
Dial = EXIT_IP:8445

[Transport "yandex"]
Priority = 100
URL = YOUR_YANDEX_DOC_URL
```

## What actually happens

1. Both transports start immediately.
2. If the document transport hits a check, the exit sends a control message
   over any transport still working — usually `direct`.
3. The app receives the request and opens its built-in browser behind a
   local proxy that runs through the tunnel and the exit.
4. The check is passed from the exit's address; cookies go back to the
   stuck transport, which reconnects and carries on — often with no user
   interaction at all, since a real browser from the exit's address is
   usually let through to the document immediately.
5. Cookies persist in `--cookie-store` (`./cookies-<transport>.json` by
   default) across restarts, so the same document usually doesn't need the
   check solved again.

## Troubleshooting

- **The app never connects over `direct`** — confirm the port is actually
  reachable from outside (`nc -zv EXIT_IP PORT` from another host), not
  just listening locally on the node.
- **The check never passes** — compare the secret and `--url` on both
  sides character for character; a mismatch just fails to form a session,
  with no error that specifically names the captcha.
- **`cupsonline` plus encryption** — expected not to work, see above; for
  an encrypted session use `yandex`, `vyandex`, `boards`, `mailru`, or
  `direct`.
