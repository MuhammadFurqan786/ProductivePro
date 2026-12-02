# ProductivePro

An Android focus app: block distracting apps and sites for a set period so you
can get work done.

> **Status:** early work from 2022, written in Java. Kept for the record; not
> maintained. For how I build apps now, see
> [quake-watch](https://github.com/MuhammadFurqan786/quake-watch).

## How it works

Blocking is done by a local VPN service rather than root — the app holds a
VPN interface and drops traffic to blocked destinations. That part is built on
**[NetGuard](https://github.com/M66B/NetGuard)** by Marcel Bokhorst, included
here as the `netguard` module.

The `app` module adds the productivity layer on top: accounts, the focus
session, and the app's own UI.

## Features

- Sign up / log in
- Per-app blocking rules
- DNS and traffic forwarding settings
- Access log
- Pro tier

## Licence

**GPL-3.0-or-later.**

This is not a free choice — NetGuard is GPL-3.0, and a work that includes it
must be released under the same licence. See [LICENSE](LICENSE) for the full
text and [NOTICE](NOTICE) for attribution.

If you reuse anything here, the GPL's terms apply to your work too.

## Building

Add your own `app/google-services.json` and `netguard/google-services.json`
from a Firebase project, and an SDK path in `local.properties`.
