# Changelog

All notable public releases of **ProPlus Algo** desktop application by **PROPLUS TECH**.

## [v1.0.13] — 2026-12-21
### Added
- Standalone **Admin Minimum Capital Guard** (`5. Minimum Capital Guard (Live & Demo)`) enforcing minimum capital across both **Live Broker** and **Paper/Demo** accounts.
- **Pre-order capital verification** inside trade execution that fetches fresh margin/balance before every BUY order and blocks orders with a clear *Available vs Required ₹* warning when insufficient.
- **Multi-session Opening Rectangle windows (1–6)** configurable by administrators in Strategy Studio.
- Cost-aware institutional backtest engine and **TP × SL parameter sweep optimizer** in the Admin Strategy Studio.
- Native **macOS Intel (`x64`)** installer alongside **Apple Silicon (`arm64`, M1–M5)** `.dmg` and `.zip` bundles.
- Registered **macOS (`darwin`) `v1.0.13`** in the self-hosted in-app updater (alongside `win32`).

### Changed
- Redesigned position sizing into **3 clear boxes**: `Units per Lot (Lot Size) × Number of Lots = Total Quantity (auto-calculated)`.
- Clarified rule control labels (`Rectangle Start / End`, `Order Fill Timeout`).

### Fixed
- Fixed macOS packaging CI workflow: unset empty signing secrets before packaging, added unique architecture-suffixed DMG volume titles, built `arm64` and `x64` sequentially to prevent `hdiutil detach` volume collisions, and verified ad-hoc code signing with `lipo -info` and `codesign --verify --deep --strict`.

## [v1.0.12] — 2026-12-19
### Added
- Weekend trading lock for standard user accounts (`Bot Locked (Weekend)`).
- Strategy Studio session window controls for administrators (toggle window lock, toggle weekend lock, configure start/end IST times).
- Custom **Clear Journal** dialog with filters for Demo/Paper trades, Live trade records, date scope (`Today`, `Older than 7D`, `Older than 30D`, `All Dates`), and optional demo session counter reset (open positions are never deleted).
- Automatic attachment of sanitized diagnostic logs (tokens, API keys, passwords, and TOTP scrubbed) on Support ticket submission, with 4-second live auto-refresh.
- Native Linux installers (`.AppImage` and `.deb`).

### Changed
- Updater download progress bar now calculates `%` reliably from `downloadedBytes / sizeBytes` when streaming responses omit `Content-Length`.
- **Auto-install when download finishes** is now enabled by default.
- Subscription plan display names simplified to **Proplus Trial Plan**, **Proplus Monthly Plan**, **Proplus Quarter Plan**, **Proplus Half-Yearly Plan**, and **Proplus Annual Plan**.
- **Billing & Razorpay Receipts** moved to the bottom of Account & Security showing 5 visible rows with a vertical scrollbar.
- FAQ entries un-merged, reviewed, and expanded (17 standalone items).
- Market flow and breadth labels updated to neutral terminology (`Put-Heavy Flow`, `Call-Heavy Flow`, `Positive Breadth`, `Negative Breadth`, `Above VWAP`, `Below VWAP`).
- Redesigned **Indicators** menu rendered via a viewport-clamped portal so it never clips or shifts the chart in fullscreen mode.

## [v1.0.11] — 2026-12-19
### Fixed
- Strictly locked standard user accounts outside the `09:00–10:30 AM IST` session window (previously only checked after `10:30 AM IST`).
- Switched desktop local server to a stable preferred loopback port (`47831` with fallback) so login sessions and preferences persist across restarts and updates.

## [v1.0.10] — 2026-12-19
### Fixed
- Desktop Google Sign-In now opens in the user's system default browser (RFC 8252 loopback callback) instead of an embedded Electron window, resolving Google's *"This browser or app may not be secure"* error.
- Added clean browser sign-in confirmation page with automatic focus back to ProPlus Algo.

## [v1.0.9] — 2026-12-18
### Added
- Self-hosted in-app updater with release notes, download progress bar, SHA-256 verification, auto-install option, and manual **Check for Updates** button.
- Redesigned user FAQ, option chart candle loading fallback, and stricter authenticated broker API endpoints.
