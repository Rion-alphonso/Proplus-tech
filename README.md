# ProPlus Algo — Public Releases & Changelogs

Official public distribution repository for **ProPlus Algo** desktop installers, SHA-256 checksums, and release notes by **PROPLUS TECH**.

> This repository hosts compiled releases and changelogs only. No application source code, API keys, or credentials are stored here.

## Latest Release: `v1.0.18` (2026-12-24)

- **Release Page:** [github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.18](https://github.com/Rion-alphonso/Proplus-tech/releases/tag/v1.0.18)
- **Full Changelog:** [CHANGELOG.md](./CHANGELOG.md)

### Highlights in `v1.0.18`
- **Live Execution Safety Hardening:** Fixed the `v1.0.17` unconfirmed-fill regression (`fill_confirmed: false` keeps `filled_qty = 0`), added SL-LMT → LMT target exit fill polling, completed Upstox & Dhan `LOCAL_DIRECT` parity (tick snap, limit protection, freeze slicing, SL leg, `modify_order`), hardened duplicate-SELL guards, `LIVE→PAPER` exit safety, anti-resurrection TTL, crash-safe pending-trade checkpoint, and `CRITICAL_ALERT` banners.
- **Local Sahi Candles & Feed Hardening:** Desktop Option A fetches Sahi candles/quotes/option chains directly via local vault token (incl. `NIFTY 50` spot ID `10854` and cached symbol resolution), plus `SystemFeedConfig` DB fallback and `feed_connected`/`feed_source` status display.
- **IPv6 & 7-Day Lock Prevention:** Forced IPv4 (`family: 4`) on desktop broker HTTPS calls, removed silent `localSystemIp` auto-binding, added the **Pre-Whitelist Confirmation Modal** (strict IPv4/CGNAT `100.64.0.0/10` check, 7-day drift warning, Primary+Secondary slots, cooldown countdowns).
- **SEBI Path A White-Box Alignment:** Removed `FORCE_ON`/`FORCE_BOT_ON`/`lock_user_toggle` (retaining emergency Stop Bot Kill-Switch), stopped DB-only fake force-closes, converted strategy pushes to opt-in drafts (`STRATEGY_VERSION_AVAILABLE`), added desktop 6 OPS `TokenBucketRateLimiter` + `algo_id` + IPv4-scrubbed `order_audit.jsonl`, removed server static-IP paste instructions, and added F&O Risk Disclosure & SCORES 2.0 / SMART ODR escalation details.

### Download `v1.0.18`

| Platform | Installer | Size | SHA-256 Checksum |
|---|---|---|---|
| **Windows (64-bit x64)** | [Proplus.Algo.Setup.1.0.18.exe](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.18/Proplus.Algo.Setup.1.0.18.exe) | 74.67 MB | `b78c8ff9a56edceedc65678e518a66774f5c608177b12d6ba60884b0feae78e0` |
| **macOS Apple Silicon (`arm64`, M1–M5 `.dmg`)** | [Proplus.Algo-1.0.18-arm64.dmg](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.18/Proplus.Algo-1.0.18-arm64.dmg) | 98.97 MB | `347d1579ef2be4748858c5cd8da11dff77da80ceca4feff62397d8435aded0c8` |
| **macOS Apple Silicon (`arm64`, M1–M5 `.zip`)** | [Proplus.Algo-1.0.18-arm64.zip](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.18/Proplus.Algo-1.0.18-arm64.zip) | 94.76 MB | `11fee784ba6ba75dd6d0d209215964c0f21d152dcc4aa342a5d851bbbf65163e` |
| **macOS Intel (`x64` `.dmg`)** | [Proplus.Algo-1.0.18-x64.dmg](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.18/Proplus.Algo-1.0.18-x64.dmg) | 105.88 MB | `75898af14079b20774ca143345358e95f14066fc4bd2900a6aa33356771396d2` |
| **macOS Intel (`x64` `.zip`)** | [Proplus.Algo-1.0.18-x64.zip](https://github.com/Rion-alphonso/Proplus-tech/releases/download/v1.0.18/Proplus.Algo-1.0.18-x64.zip) | 101.66 MB | `b399634a98c31561de8ea923d5f2079d4ba92cebcd940ca0ddeab04e5ad731be` |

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
Get-FileHash "Proplus.Algo.Setup.1.0.18.exe" -Algorithm SHA256
```

**macOS:**
```bash
shasum -a 256 "Proplus.Algo-1.0.18-arm64.dmg"
```

**Linux:**
```bash
sha256sum "Proplus.Algo-1.0.12-x86_64.AppImage"
```

Compare the output hash against the corresponding `.sha256` file attached to each release.

## Install Notes
- **Windows (`x64`):** Run `Proplus.Algo.Setup.1.0.18.exe`.
- **macOS (Ad-hoc Signed):** Drag `Proplus Algo.app` into `/Applications`. If Gatekeeper warns on first launch, run: `xattr -cr "/Applications/Proplus Algo.app"`.
- **System Requirements:** Windows 10/11 (64-bit) or macOS 12+ (`arm64` M1–M5 or Intel `x64`), 4 GB RAM min (8 GB recommended), 500 MB free disk, broadband internet, 1280×720 display min (1440×900 recommended).

## Support & Compliance
- **Support:** support@proplusalgo.com · compliance@proplusalgo.com (Mon–Fri 08:30 AM – 06:00 PM IST, Sat 10:00 AM – 02:00 PM IST)
- Financial markets carry substantial risk. No algorithm guarantees profits or eliminates losses. ProPlus Algo does not represent itself as SEBI-approved, registered, or authorized unless independently verified.
