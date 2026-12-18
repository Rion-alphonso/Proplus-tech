# ProPlus Algo — Public Releases & Changelogs

Official public distribution repository for **ProPlus Algo** desktop installers, SHA-256 checksums, and release notes by **PROPLUS TECH**.

> This repository hosts compiled releases and changelogs only. No application source code or credentials are stored here.

## Latest Release: `v1.0.12`

- **Release Page:** [github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.12](https://github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.12)
- **Full Changelog:** [CHANGELOG.md](./CHANGELOG.md)

| Platform | Installer | Size | SHA-256 Checksum |
|---|---|---|---|
| **Windows (64-bit x64)** | [Proplus.Algo.Setup.1.0.12.exe](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo.Setup.1.0.12.exe) | 74.64 MB | `234ace3ab53ddf7b1c6f854373ed6912f7c92a6c6b9b2cc45361d00df6c0ad45` |
| **Windows (ARM64)** | [Proplus.Algo.Setup.1.0.12-arm64.exe](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo.Setup.1.0.12-arm64.exe) | 70.22 MB | `a5539542dd6cf362d90df228a3fcd80c763e6acc01dd10694bb8a990457cd1e0` |
| **Linux (.AppImage)** | [Proplus.Algo-1.0.12-x86_64.AppImage](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo-1.0.12-x86_64.AppImage) | 95.88 MB | `443d914ddd3b6ec78f423b6e2ba9be2738b8fa0af0fa9b9317aac123824310d7` |
| **Linux (.deb)** | [Proplus.Algo-1.0.12-amd64.deb](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo-1.0.12-amd64.deb) | 66.52 MB | `71986d6b1c10d5e2fce3f36dd0cbbf01c0fef1d78d956673552916acaab1c560` |
| **macOS (.dmg)** | [Proplus.Algo-1.0.12-arm64.dmg](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo-1.0.12-arm64.dmg) | 99.75 MB | `08bc2bb74b2673db22d5f6ee87c4b7873126be7c94472cea16c99fd6451b78ba` |
| **macOS (.zip)** | [Proplus.Algo-1.0.12-arm64.zip](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo-1.0.12-arm64.zip) | 95.54 MB | `060edb20761d6ee5dead5629084e42439c973eeb2db809067bd0a13916a3a18d` |

## Verify Downloaded Files (SHA-256)

**Windows (PowerShell):**
```powershell
Get-FileHash "Proplus Algo Setup 1.0.12.exe" -Algorithm SHA256
```

**Linux / macOS:**
```bash
sha256sum "Proplus.Algo-1.0.12-x86_64.AppImage"
```

Compare the output hash against the corresponding `.sha256` file attached to each release.

## Install Notes
- **Windows:** Run the setup installer (`Proplus.Algo.Setup.1.0.12.exe`). Existing accounts, trade journals, and preferences persist across upgrades.
- **Linux (.AppImage):** Run `chmod +x Proplus.Algo-1.0.12-x86_64.AppImage && ./Proplus.Algo-1.0.12-x86_64.AppImage`. On Ubuntu 22.04+ / Debian 12+, install `libfuse2` if prompted.
- **Linux (.deb):** Run `sudo dpkg -i Proplus.Algo-1.0.12-amd64.deb`.
- **macOS (Apple Silicon arm64):** Open `Proplus.Algo-1.0.12-arm64.dmg` and drag **Proplus Algo** into Applications. On first launch (unsigned build), use `Right-click → Open` or run `xattr -cr "/Applications/Proplus Algo.app"`.

## In-App Updates
Already installed? Open **Profile → Trading Preferences → Check for Updates** inside ProPlus Algo to download and install updates with automatic SHA-256 verification.

## Supported Integrations
- **Brokers:** Upstox, Dhan (DhanHQ), Sahi
- **Simulation:** Built-in ProPlus Demo Account (`₹2,00,000` Paper Trading)

## Baseline System Requirements *(Estimated)*
- **Windows:** Windows 10/11 (64-bit), 4 GB RAM min (8 GB recommended), 500 MB free disk, broadband internet, 1280×720 display min (1440×900 recommended)
- **Linux:** Ubuntu 22.04+ / Debian 12+ (64-bit), 4 GB RAM min (8 GB recommended), 500 MB free disk, broadband internet, 1280×720 display min (1440×900 recommended)
- **macOS:** macOS 12 Monterey or later (Apple Silicon arm64 build available)

## Support & Compliance
- **Support:** proplussupport.verify@gmail.com · proplus.support@gmail.com (Mon–Fri 08:30 AM – 06:00 PM IST, Sat 10:00 AM – 02:00 PM IST)
- Financial markets carry substantial risk. No algorithm guarantees profits or eliminates losses. ProPlus Algo does not represent itself as SEBI-approved, registered, or authorized unless independently verified.
