# ProPlus Algo — Public Releases & Changelogs

Official public distribution repository for **ProPlus Algo** desktop installers, SHA-256 checksums, and release notes by **PROPLUS TECH**.

> This repository hosts compiled releases and changelogs only. No application source code, API keys, or credentials are stored here.

## Latest Release: `v1.0.13` (2026-12-21)

- **Release Page:** [github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.13](https://github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.13)
- **Full Changelog:** [CHANGELOG.md](./CHANGELOG.md)

### Highlights in `v1.0.13`
- **Minimum Capital Guard (Live & Demo):** Standalone admin-controlled minimum capital requirement applied to both Live Broker and Paper/Demo accounts.
- **Pre-Order Capital Verification:** Checks live margin / paper balance right before every BUY order and blocks execution with a clear *Available vs Required ₹* warning if funds are insufficient.
- **Clearer 3-Box Position Sizing:** `Units per Lot × Number of Lots = Total Quantity (auto-calculated)`.
- **Multi-Session Rectangles & Institutional Backtesting:** Support for 1–6 Opening Rectangle sessions per day plus cost-aware backtesting and TP × SL parameter sweep optimization in Admin Strategy Studio.
- **macOS Dual-Architecture Release:** Native **Apple Silicon (`arm64`, M1–M5)** and **Intel (`x64`)** `.dmg` and `.zip` packages built sequentially with verified ad-hoc signing.

### Download `v1.0.13`

| Platform | Installer | Size | SHA-256 Checksum |
|---|---|---|---|
| **Windows (64-bit x64)** | [Proplus.Algo.Setup.1.0.13.exe](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.13/Proplus.Algo.Setup.1.0.13.exe) | 74.63 MB | `2e864309674175d1f3b8d39fbbbe9b0cbcb1d7b24879cf6ec0d863141973885f` |
| **macOS Apple Silicon (`arm64`, M1–M5 `.dmg`)** | [Proplus.Algo-1.0.13-arm64.dmg](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.13/Proplus.Algo-1.0.13-arm64.dmg) | 98.92 MB | `2bbd045e6ad51fa9400b4bd6364fea4648c9419869ef38463363b83b32664e3a` |
| **macOS Apple Silicon (`arm64`, M1–M5 `.zip`)** | [Proplus.Algo-1.0.13-arm64.zip](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.13/Proplus.Algo-1.0.13-arm64.zip) | 94.71 MB | `006bd38050bee89211b27d52a4391b7183324a39ceace0f7de98e2b65cf87688` |
| **macOS Intel (`x64` `.dmg`)** | [Proplus.Algo-1.0.13-x64.dmg](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.13/Proplus.Algo-1.0.13-x64.dmg) | 105.79 MB | `ed952980dc22e709c4a59f258fb1d0c7d9bda55a263259af14cb4e6fb74a56da` |
| **macOS Intel (`x64` `.zip`)** | [Proplus.Algo-1.0.13-x64.zip](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.13/Proplus.Algo-1.0.13-x64.zip) | 101.61 MB | `10aaf4d1905e7aeb138e392e3ba63df7b81cf0e6e95bf29de16222675114f677` |

### Previous Platform Builds (`v1.0.12`)
Linux and Windows ARM64 installers remain available under [v1.0.12](https://github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.12):

| Platform | Installer | Size | SHA-256 Checksum |
|---|---|---|---|
| **Windows (ARM64)** | [Proplus.Algo.Setup.1.0.12-arm64.exe](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo.Setup.1.0.12-arm64.exe) | 70.22 MB | `a5539542dd6cf362d90df228a3fcd80c763e6acc01dd10694bb8a990457cd1e0` |
| **Linux (`.AppImage`)** | [Proplus.Algo-1.0.12-x86_64.AppImage](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo-1.0.12-x86_64.AppImage) | 95.88 MB | `443d914ddd3b6ec78f423b6e2ba9be2738b8fa0af0fa9b9317aac123824310d7` |
| **Linux (`.deb`)** | [Proplus.Algo-1.0.12-amd64.deb](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo-1.0.12-amd64.deb) | 66.52 MB | `71986d6b1c10d5e2fce3f36dd0cbbf01c0fef1d78d956673552916acaab1c560` |

## Verify Downloaded Files (SHA-256)

**Windows (PowerShell):**
```powershell
Get-FileHash "Proplus.Algo.Setup.1.0.13.exe" -Algorithm SHA256
```

**macOS:**
```bash
shasum -a 256 "Proplus.Algo-1.0.13-arm64.dmg"
```

**Linux:**
```bash
sha256sum "Proplus.Algo-1.0.12-x86_64.AppImage"
```

Compare the output hash against the corresponding `.sha256` file attached to each release.

## Install Notes
- **Windows (`x64`):** Run `Proplus.Algo.Setup.1.0.13.exe`. Existing accounts, trade journals, and preferences persist across upgrades (stable loopback port `47831`).
- **macOS (Apple Silicon M1–M5 & Intel):** Open the matching `.dmg` (`arm64` for M1–M5, `x64` for Intel) and drag **Proplus Algo.app** into **Applications**. On first launch (ad-hoc signed build), if Gatekeeper shows *"is damaged and can't be opened"*, run once in Terminal:
  ```bash
  xattr -cr "/Applications/Proplus Algo.app"
  ```
- **Linux (`.AppImage`):** Run `chmod +x Proplus.Algo-1.0.12-x86_64.AppImage && ./Proplus.Algo-1.0.12-x86_64.AppImage`. On Ubuntu 22.04+ / Debian 12+, install `libfuse2` if prompted.
- **Linux (`.deb`):** Run `sudo dpkg -i Proplus.Algo-1.0.12-amd64.deb`.

## In-App Updates
Already installed? Open **Profile → Trading Preferences → Check for Updates** inside ProPlus Algo to download and install updates with automatic SHA-256 verification (**Windows `win32`** and **macOS Apple Silicon `darwin`** are both on `v1.0.13`).

## Supported Integrations & Plans
- **Brokers:** Upstox (OAuth v2), Dhan (DhanHQ v2), Sahi
- **Simulation:** Built-in ProPlus Demo Account (`₹2,00,000` Paper Trading)
- **Plans:** Proplus Trial Plan · Proplus Monthly Plan · Proplus Quarter Plan · Proplus Half-Yearly Plan · Proplus Annual Plan

## Baseline System Requirements
- **Windows:** Windows 10/11 (64-bit), 4 GB RAM min (8 GB recommended), 500 MB free disk, broadband internet, 1280×720 display min (1440×900 recommended)
- **macOS:** macOS 12 Monterey or later (native `arm64` M1–M5 and Intel `x64` builds available)
- **Linux:** Ubuntu 22.04+ / Debian 12+ (64-bit), 4 GB RAM min (8 GB recommended), 500 MB free disk, broadband internet, 1280×720 display min (1440×900 recommended)

## Support & Compliance
- **Support:** proplussupport.verify@gmail.com · proplus.support@gmail.com (Mon–Fri 08:30 AM – 06:00 PM IST, Sat 10:00 AM – 02:00 PM IST)
- Financial markets carry substantial risk. No algorithm guarantees profits or eliminates losses. ProPlus Algo does not represent itself as SEBI-approved, registered, or authorized unless independently verified.
