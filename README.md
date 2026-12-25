<div align="center">

<img src="social/og.png" alt="Gryvia Apple: Your Macs, scheduled. The app window shows demo data.">

# Gryvia Apple

### Your Macs, scheduled.

**A control plane for Apple silicon fleets.** Memory-aware admission, quotas, live GPU cores and signed provenance, in a notarized Mac app.

[Website](https://zyvorai.github.io/gryvia-apple/) · [Getting started](docs/GETTING-STARTED.md) · [User guide](docs/USER-GUIDE.md) · [FAQ](docs/FAQ.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

</div>

## Download the 30-day trial

**[Download Gryvia-0.5.2.dmg](https://github.com/zyvorai/gryvia-apple/releases/download/v0.5.2/Gryvia-0.5.2.dmg)** ([release page](https://github.com/zyvorai/gryvia-apple/releases/tag/v0.5.2)). Developer ID signed and notarized.

- macOS 15 or later, Apple silicon.
- The app runs without a key. For a free 30-day trial key, email sales@zyvor.dev. No data is lost when it ends; a commercial license is required to keep using it.
- SHA-256: `a1e406d73bffd4492f4876f577b498ffc4bb0a1a26b46d71775ae06dd4d8251d`
- Verify: `shasum -a 256 -c Gryvia-0.5.2.dmg.sha256` (the checksum file is attached to the release).

## Screenshots

<table>
<tr>
<td><img src="site/img/mac-live-light.jpg" alt="Live pane: 100 GPU cores across 2 online Macs, the scheduling queue and per-Mac core grids"></td>
<td><img src="site/img/mac-fleet-light.jpg" alt="Fleet pane: two online Macs with owner policy and Drain"></td>
<td><img src="site/img/mac-models-light.jpg" alt="Model hub pane: three ready models with Benchmark, Quantise, Deploy and Copy path"></td>
</tr>
<tr><td align="center">Live</td><td align="center">Fleet</td><td align="center">Model hub</td></tr>
</table>

Demo data on a simulated fleet, not a real one.

## Features

- **Memory-aware admission:** jobs are placed against each Mac's unified-memory budget, with priorities, tenant quotas and fairness weights.
- **Live fleet view:** GPU cores lit by measured utilisation, thermal state, drain and resume, alerts.
- **Owner-aware Macs:** run only when idle, yield when the owner returns, respect battery, Low Power Mode and calls.
- **One endpoint:** an OpenAI-style gateway with streaming, replicas on several Macs and one failover before the first byte.
- **Signed provenance:** node-signed attestations and verified chains for model artifacts.
- **Model workbench:** onboard from Hugging Face with a size cap and SHA-256, benchmark, evaluate, fine-tune with MLX LoRA, sweep a grid.
- **MCP server and Shortcuts actions** (read-only by default).

## Requirements

macOS 15 or later on Apple silicon. A second Mac is optional.

## Trial and licence

The app runs without a key. For a free 30-day trial key, email sales@zyvor.dev. No data is lost when it ends; a commercial license is required to keep using it. Licences and plans: https://zyvor.dev/buy#gryvia. Prices: Personal INR 4,299 one-time (about US$43 excl. tax outside India); Solo (up to 5 Macs) INR 4,999 per year (about US$50); Team (up to 25 Macs) INR 19,999 per year (about US$202). Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev. The licence text is in [LICENSE](LICENSE); see also [docs/COMMERCIAL-LICENSE.md](docs/COMMERCIAL-LICENSE.md).

## Uninstall

Quit Gryvia and delete `Gryvia.app` from Applications. Deleting the app does not remove what it created elsewhere. To erase everything, also delete:

- `~/Library/Application Support/Gryvia/` (this Mac's signing identity for provenance, `node-ed25519.key`, and job working folders)
- `~/Library/Logs/Gryvia/` (logs of the background services, if you installed them)
- the Keychain item with service `dev.zyvor.gryvia.admin` (the access token the app saved)

If you installed the optional background services with `scripts/install-agent.py` or `scripts/install-server.py`, remove them first with the same script and `--uninstall` (the scripts are inside the app, in `Gryvia.app/Contents/Resources/gryvia/scripts/`; `install-agent.py` still requires its `--binary` and `--config` arguments). That unloads and deletes `~/Library/LaunchAgents/dev.zyvor.gryvia.agent.plist` and `dev.zyvor.gryvia.server.plist`. The Homebrew cask, if you used it, removes these paths with `brew uninstall --cask --zap gryvia`.

## Honest limits

One GPU per Mac; GPU utilisation is device-wide, not per job; reservations are admission bookkeeping, not isolation; energy is an estimate; training is single-Mac LoRA; there is no sandbox around runtimes, so enrol only Macs you would let an admin run code on. Replicas across two physical Macs are not yet measured. See [SECURITY.md](SECURITY.md).

## Docs

[Getting started](docs/GETTING-STARTED.md) · [User guide](docs/USER-GUIDE.md) · [FAQ](docs/FAQ.md) · [Commercial licence](docs/COMMERCIAL-LICENSE.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

This repository holds the documentation, the website and the downloads. **The Gryvia Apple source code is private.**

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Gryvia Apple Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
