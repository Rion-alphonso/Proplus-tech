# ProPlus Algo — Public Releases & Changelogs

Official public distribution repository for **ProPlus Algo** desktop installers, SHA-256 checksums, and release notes by **PROPLUS TECH**.

> This repository hosts compiled releases and changelogs only. No application source code or credentials are stored here.

## Latest Release: `v1.0.12`

- **Release Page:** [github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.12](https://github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.12)
- **Full Changelog:** [CHANGELOG.md](./CHANGELOG.md)

| Platform | Installer | Size | SHA-256 Checksum |
|---|---|---|---|
| **Windows (64-bit)** | [Proplus.Algo.Setup.1.0.12.exe](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo.Setup.1.0.12.exe) | 74.64 MB | `234ace3ab53ddf7b1c6f854373ed6912f7c92a6c6b9b2cc45361d00df6c0ad45` |
| **Linux (.AppImage)** | [Proplus.Algo-1.0.12-x86_64.AppImage](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo-1.0.12-x86_64.AppImage) | 95.88 MB | `443d914ddd3b6ec78f423b6e2ba9be2738b8fa0af0fa9b9317aac123824310d7` |
| **Linux (.deb)** | [Proplus.Algo-1.0.12-amd64.deb](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.12/Proplus.Algo-1.0.12-amd64.deb) | 66.52 MB | `71986d6b1c10d5e2fce3f36dd0cbbf01c0fef1d78d956673552916acaab1c560` |
| **macOS (.dmg)** | Coming soon | — | — |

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

## In-App Updates
Already installed? Open **Profile → Trading Preferences → Check for Updates** inside ProPlus Algo to download and install updates with automatic SHA-256 verification.

## Supported Integrations
- **Brokers:** Upstox, Dhan (DhanHQ), Sahi
- **Simulation:** Built-in ProPlus Demo Account (`₹2,00,000` Paper Trading)

## Baseline System Requirements *(Estimated)*
- **Windows:** Windows 10/11 (64-bit), 4 GB RAM min (8 GB rec.), 500 MB free disk, broadband internet, 1280×720 display min (1440×900 rec.)
- **Linux:** Ubuntu 22.04+ / Debian 12+ (64-bit), 4 GB RAM min (8 GB rec.), 500 MB free disk, broadband internet, 1280×720 display min (1440×900 rec.)
- **macOS:** macOS 12 Monterey or later (build coming soon)

## Support & Compliance
- **Support:** support@proplusalgo.com (Mon–Fri 08:30 AM – 06:00 PM IST, Sat 10:00 AM – 02:00 PM IST)
- **Compliance:** compliance@proplusalgo.com
- Financial markets carry substantial risk. No algorithm guarantees profits or eliminates losses. ProPlus Algo does not represent itself as SEBI-approved, registered, or authorized unless independently verified.
