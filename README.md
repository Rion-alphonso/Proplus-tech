# ProPlus Algo — Public Releases & Changelogs

Official public distribution repository for **ProPlus Algo** desktop installers, SHA-256 checksums, and release notes by **PROPLUS TECH**.

> This repository hosts compiled releases and changelogs only. No application source code, API keys, or credentials are stored here.

## Latest Release: `v1.0.17` (2026-12-23)

- **Release Page:** [github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.17](https://github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.17)
- **Full Changelog:** [CHANGELOG.md](./CHANGELOG.md)

### Highlights in `v1.0.17`
- **Local Vault Session Status Fix:** Desktop `getTokenStatus()` / `getBrokerStatus()` read directly from your Local Encrypted Vault (`SAHI`, `UPSTOX`, `DHAN`), eliminating false *"Session Expired"* blockers at start.
- **Dynamic Sahi Symbol Resolution:** Resolves display labels (e.g. `NIFTY 25000 CE`) to exact spaceless Sahi exchange symbols with live `lot_size`, `tick_size_paise`, and `freeze_quantity` metadata.
- **Atomic SL-LMT Exits & Cancel-Fail Guard:** `TARGET_HIT` atomically converts resting Sahi SL-LMT orders to LMT, and `STOP_LOSS_HIT` cancels first with order-outcome checks to guard against duplicate `SELL` orders.
- **Async Order Fill Confirmation & Multi-Slice Partial Fill Recovery:** Confirms execution before placing the protective SL-LMT leg and preserves already-filled slices (`PARTIAL`) if a later slice fails.
- **Cross-Account Isolation & Journal Integrity:** Removed cross-account credential fallbacks across reconcilers and watchdog; local execution sync merges metadata cleanly without reopening `CLOSED` trades.
- **Connectivity Update:** Updated desktop API endpoint to restore login, Google SSO, and in-app updates.

### Download `v1.0.17`

| Platform | Installer | Size | SHA-256 Checksum |
|---|---|---|---|
| **Windows (64-bit x64)** | [Proplus.Algo.Setup.1.0.17.exe](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.17/Proplus.Algo.Setup.1.0.17.exe) | 74.66 MB | `fe965e1513bc2bbb3519c7199fe7b00ae296fec12f244366c0b046ad2589a858` |
| **macOS Apple Silicon (`arm64`, M1–M5 `.dmg`)** | [Proplus.Algo-1.0.17-arm64.dmg](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.17/Proplus.Algo-1.0.17-arm64.dmg) | 98.96 MB | `b6368bb74ea331943c01279a51f22545bd2810ac97a0572d86c11209cd38a574` |
| **macOS Apple Silicon (`arm64`, M1–M5 `.zip`)** | [Proplus.Algo-1.0.17-arm64.zip](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.17/Proplus.Algo-1.0.17-arm64.zip) | 94.74 MB | `919d0ed8aaf43323a3c3cbc5c5e72cceddc4b54e20581c40ce0f4afe1416c756` |
| **macOS Intel (`x64` `.dmg`)** | [Proplus.Algo-1.0.17-x64.dmg](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.17/Proplus.Algo-1.0.17-x64.dmg) | 105.83 MB | `474c54a9edc00f42ccfde614072a81d683bfd70afe5c5b4ac83907605fa37e02` |
| **macOS Intel (`x64` `.zip`)** | [Proplus.Algo-1.0.17-x64.zip](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.17/Proplus.Algo-1.0.17-x64.zip) | 101.64 MB | `ba3ba8197b614a3c7c8ca73839a59cdd27cae6af6379e0551ff077a33b21a7e9` |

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
Get-FileHash "Proplus.Algo.Setup.1.0.17.exe" -Algorithm SHA256
```

**macOS:**
```bash
shasum -a 256 "Proplus.Algo-1.0.17-arm64.dmg"
```

**Linux:**
```bash
sha256sum "Proplus.Algo-1.0.12-x86_64.AppImage"
```

Compare the output hash against the corresponding `.sha256` file attached to each release.

## Install Notes
- **Windows (`x64`):** Run `Proplus.Algo.Setup.1.0.17.exe`.
- **macOS (Ad-hoc Signed):** Drag `Proplus Algo.app` into `/Applications`. If Gatekeeper warns on first launch, run: `xattr -cr "/Applications/Proplus Algo.app"`.
- **System Requirements:** Windows 10/11 (64-bit) or macOS 12+ (`arm64` M1–M5 or Intel `x64`), 4 GB RAM min (8 GB recommended), 500 MB free disk, broadband internet, 1280×720 display min (1440×900 recommended).

## Support & Compliance
- **Support:** support@proplusalgo.com · compliance@proplusalgo.com (Mon–Fri 08:30 AM – 06:00 PM IST, Sat 10:00 AM – 02:00 PM IST)
- Financial markets carry substantial risk. No algorithm guarantees profits or eliminates losses. ProPlus Algo does not represent itself as SEBI-approved, registered, or authorized unless independently verified.
