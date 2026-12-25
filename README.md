<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Gryvia Apple: your Macs, scheduled. A control plane for Apple silicon fleets.">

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

<table>
<tr>
<td width="33%" valign="top">

**Memory-aware admission**

Jobs are placed against each Mac's unified-memory budget, with priorities, tenant quotas and fairness weights.

</td>
<td width="33%" valign="top">

**Live fleet view**

GPU cores lit by measured utilisation, thermal state, drain and resume, alerts.

</td>
<td width="33%" valign="top">

**Owner-aware Macs**

Run only when idle, yield when the owner returns, respect battery, Low Power Mode and calls.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**One endpoint**

An OpenAI-style gateway with streaming, replicas on several Macs and one failover before the first byte.

</td>
<td width="33%" valign="top">

**Signed provenance**

Node-signed attestations and verified chains for model artifacts.

</td>
<td width="33%" valign="top">

**Model workbench**

Onboard from Hugging Face with a size cap and SHA-256, benchmark, evaluate, fine-tune with MLX LoRA, sweep a grid.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**MCP and Shortcuts**

MCP server and Shortcuts actions (read-only by default).

</td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
  U["Mac app, CLI,<br/>MCP, Shortcuts"] --> C["Control plane<br/>admission, quotas, fairness"]
  G["OpenAI-style gateway"] --> R["Model replicas<br/>one per Mac"]
  C <--> A["Agent on each Mac<br/>signs job attestations"]
  A --> R
```

More: [User guide](docs/USER-GUIDE.md).

## Honest limits

One GPU per Mac; GPU utilisation is device-wide, not per job; reservations are admission bookkeeping, not isolation; energy is an estimate; training is single-Mac LoRA; there is no sandbox around runtimes, so enrol only Macs you would let an admin run code on. Replicas across two physical Macs are not yet measured. See [SECURITY.md](SECURITY.md).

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

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends. Commercial licence terms: [docs/COMMERCIAL-LICENSE.md](docs/COMMERCIAL-LICENSE.md).
