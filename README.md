<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/gryvia-apple-banner-dark.png">
  <img src="docs/social/gryvia-apple-banner-light.png" width="840" alt="Gryvia Apple: your Macs, scheduled. A control plane for Apple silicon fleets.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/gryvia-apple?label=release&color=0071e3)](https://github.com/zyvorai/gryvia-apple/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/gryvia-apple/) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Licence](docs/COMMERCIAL-LICENSE.md)

</div>

**A control plane for Apple silicon fleets.** Memory-aware admission, quotas, live GPU cores and signed provenance, in a notarized Mac app.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/img/hero-live-dark-1200.webp">
  <img src="site/assets/img/hero-live-light-1200.webp" alt="The Live pane: GPU cores, the scheduling queue and per-Mac core grids (demo data)." width="100%">
</picture>

*Demo data on a simulated fleet, not a real one.*

<a id="download-the-30-day-trial"></a>

## Quickstart

1. Download the `.dmg` from the [latest release](https://github.com/zyvorai/gryvia-apple/releases/latest). Developer ID signed and notarized.
2. Verify it with the attached checksum file: `shasum -a 256 -c Gryvia-*.dmg.sha256`.
3. Drag Gryvia to Applications and follow [Getting started](docs/GETTING-STARTED.md).

You need macOS 15 or later on Apple silicon. A second Mac is optional.

## What you get

| Feature | What it does |
|---|---|
| **Memory-aware admission** | Jobs are placed against each Mac's unified-memory budget, with priorities, tenant quotas and fairness weights. |
| **Live fleet view** | GPU cores lit by measured utilisation, thermal state, drain and resume, alerts. |
| **Owner-aware Macs** | Run only when idle, yield when the owner returns, respect battery, Low Power Mode and calls. |
| **One endpoint** | An OpenAI-style gateway with streaming, replicas on several Macs and one failover before the first byte. |
| **Signed provenance** | Node-signed attestations and verified chains for model artifacts. |
| **Model workbench** | Onboard from Hugging Face with a size cap and SHA-256, benchmark, evaluate, fine-tune with MLX LoRA, sweep a grid. |
| **MCP and Shortcuts** | MCP server and Shortcuts actions (read-only by default). |

## Honest limits

One GPU per Mac; GPU utilisation is device-wide, not per job; reservations are admission bookkeeping, not isolation; energy is an estimate; training is single-Mac LoRA; there is no sandbox around runtimes, so enrol only Macs you would let an admin run code on. Replicas across two physical Macs are not yet measured. See [SECURITY.md](SECURITY.md).

## Trial and licence

The app runs without a key. For a free 30-day trial key, email sales@zyvor.dev. No data is lost when it ends; after the trial, up to 3 devices are free for your own internal operations, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md); any other continued use needs a commercial license beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md). Licences and plans: https://zyvor.dev/buy#gryvia. Prices: Personal INR 4,299 one-time (about US$43 excl. tax outside India); Solo (up to 5 Macs) INR 4,999 per year (about US$50); Team (up to 25 Macs) INR 19,999 per year (about US$202). Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev. The licence text is in [LICENSE](LICENSE); see also [docs/COMMERCIAL-LICENSE.md](docs/COMMERCIAL-LICENSE.md).

## Uninstall

Quit Gryvia and delete `Gryvia.app` from Applications. Deleting the app does not remove what it created elsewhere. To erase everything, also delete:

- `~/Library/Application Support/Gryvia/` (this Mac's signing identity for provenance, `node-ed25519.key`, and job working folders)
- `~/Library/Logs/Gryvia/` (logs of the background services, if you installed them)
- the Keychain item with service `dev.zyvor.gryvia.admin` (the access token the app saved)

If you installed the optional background services with `scripts/install-agent.py` or `scripts/install-server.py`, remove them first with the same script and `--uninstall` (the scripts are inside the app, in `Gryvia.app/Contents/Resources/gryvia/scripts/`; `install-agent.py` still requires its `--binary` and `--config` arguments). That unloads and deletes `~/Library/LaunchAgents/dev.zyvor.gryvia.agent.plist` and `dev.zyvor.gryvia.server.plist`. The Homebrew cask, if you used it, removes these paths with `brew uninstall --cask --zap gryvia`.

## Documentation

| Topic | Pages |
|---|---|
| Start | [Getting started](docs/GETTING-STARTED.md) · [User guide](docs/USER-GUIDE.md) · [FAQ](docs/FAQ.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Commercial licence](docs/COMMERCIAL-LICENSE.md) |

This repository holds the documentation, the website and the downloads. **The Gryvia Apple source code is private.**

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Gryvia Apple Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
