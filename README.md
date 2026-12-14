# Pi Radar

**Tailnet radar and Wake-on-LAN hub for a Raspberry Pi.** A tiny stdlib HTTP service bound to 127.0.0.1 and exposed only through `tailscale serve`, giving you one dashboard for presence on your LAN and tailnet.

## Features

- LAN sweep and tailnet peer view with latency (ping) checks.
- Wake-on-LAN with saved devices.
- Pi-hole status panel and quick admin links.
- Encrypted vault for stored device data (`vault_crypto.py`), with seal/lock/unlock, and an envelope handshake that keeps API payloads confidential end to end.
- Every route requires an allow-listed Tailscale login header.

## Run it

~~~bash
python3 app/server.py          # binds 127.0.0.1:8888
tailscale serve --bg --https=8448 http://127.0.0.1:8888
~~~

## Source code

The source code in this repository is encrypted with [git-crypt](https://github.com/AGWA/git-crypt) so it cannot be copied or misused.
The README, documentation, screenshots and user-facing install scripts stay readable.
Access to the source is available on request: open an issue or contact the repository owner [@lildonny901](https://github.com/lildonny901).
Once you have a key file: `git clone <repo-url> && cd <repo> && git-crypt unlock /path/to/key`.

## License

Copyright (c) 2026 Donny Buford. All rights reserved. See [LICENSE](LICENSE).
