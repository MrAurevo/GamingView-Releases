# GamingView

[![GamingView version](https://img.shields.io/github/v/release/MrAurevo/GamingView-Releases?style=flat-square&label=&color=e53935)](https://github.com/MrAurevo/GamingView-Releases/releases/latest)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![Platform: Windows 10/11 x64](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-555?style=flat-square)](#download)

A local journal of games, AI, computing and the industry that makes them, for Windows, read straight from public feeds, grouped and cross-checked.

This repository hosts the official installers. The source code is in [ViewKit](https://github.com/MrAurevo/ViewKit) (`apps/gamingview`).

![GamingView](docs/screenshots/ui.png)

## Features

A journal of games, AI, computing and the industry that makes them. Despite its name, it covers tech at large as much as video games.

- Four desks plus a front page that mixes them: **Gaming**, **AI**, **Computing** (systems, software, security, cloud, development, networks) and **Industry** (semiconductors, CPUs, GPUs, memory, peripherals, large groups).
- Actors (NVIDIA, AMD, Sony, OpenAI, TSMC, …) cross the desks. Two articles become one story when their titles are close, or when they share an actor and a product name, within 72 hours.
- **Week**, **Actors** and **Prices** (public price indices; not buying advice, and a price missing from the source is never invented).

The wire contract is described in [`apps/gamingview/schema/wire.schema.json`](https://github.com/MrAurevo/ViewKit/blob/main/apps/gamingview/schema/wire.schema.json).

Price indices are public data from their publishers (Pricify, CC BY 4.0; PriceDrift). They are not buying advice.

## Download

1. Download `GamingView_<version>_x64-setup.exe` from the [latest release](https://github.com/MrAurevo/GamingView-Releases/releases/latest).
2. Check its SHA-256 against the one given in the release note:

   ```powershell
   Get-FileHash .\GamingView_0.8.0_x64-setup.exe -Algorithm SHA256
   ```

3. Run it, then start **GamingView** from the Start menu. To update, run the newer installer over the existing install.

Windows 10 or 11, x64, with the WebView2 Runtime (already present on an up-to-date Windows; otherwise `winget install -e --id Microsoft.EdgeWebView2Runtime`).

> [!NOTE]
> **SmartScreen or antivirus warning?** The app is not code-signed, so Windows SmartScreen may warn about an unknown publisher, and an antivirus may flag it by mistake (false positive). Check that the file comes from the [releases](https://github.com/MrAurevo/GamingView-Releases/releases) and that its SHA-256 matches the one published there, then choose "More info" › "Run anyway". If it does not match, do not run it. Never turn off your antivirus for it: when in doubt, build it from source.

**Updates.** At launch, then every 6, 12 or 24 hours (Settings), GamingView reads `latest.json` from the latest release of this repository. If it is newer, a banner links to the release page. Nothing is downloaded or installed automatically; the check can be turned off in Settings.

## Privacy

No account, no telemetry, no Mr-Aurevo-X server. Every request goes straight from your computer to a public feed or data provider, which sees your IP address. [PRIVACY.md](PRIVACY.md) lists every host the app contacts, what stays on your computer and how to delete it all.

## Build from source

See the [ViewKit README](https://github.com/MrAurevo/ViewKit#build-from-source): `npm install`, `npm run check`, then `npm run installer` in `apps/gamingview`.

## Security / Contributing

Issues are welcome (bugs, ideas). Pull requests are not accepted. Security issues: see [SECURITY.md](SECURITY.md) (private reporting). Please open issues in [ViewKit](https://github.com/MrAurevo/ViewKit/issues) ([CONTRIBUTING.md](CONTRIBUTING.md)).

## Disclaimer

> [!IMPORTANT]
> **Provided as is, without warranty of any kind.** You use it at your own risk. To the extent permitted by law, the author is not liable for any damage or loss of data.
>
> **The only official downloads are the [releases of this repository](https://github.com/MrAurevo/GamingView-Releases/releases).** The author is not responsible for copies, modified versions or downloads offered anywhere else.

## License

Copyright (C) 2026 Mr-Aurevo-X. GamingView is free software under the [GNU General Public License v3.0 or later](LICENSE), provided as is, without warranty of any kind. See [NOTICE](NOTICE), [TERMS.md](TERMS.md), [TRADEMARK.md](TRADEMARK.md) (names and logos are not covered by the GPL) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). An unofficial French note is in [LICENSE.fr.md](LICENSE.fr.md).

Versions 0.7.9 and earlier were released under the PolyForm Noncommercial License 1.0.0 and remain under that license.

---

[mraurevo.com](https://mraurevo.com)
