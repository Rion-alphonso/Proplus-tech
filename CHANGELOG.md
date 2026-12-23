# Changelog

All notable public releases of **ProPlus Algo** desktop application by **PROPLUS TECH**.

## [v1.0.18] — 2026-12-24
### Fixed & Hardened
- **Execution Safety:** Fixed `v1.0.17` unconfirmed-fill regression (`fill_confirmed: false` keeps `filled_qty = 0`), added SL-LMT → LMT exit fill polling, fixed `sahi_ws.py` `target_user_id` broadcast crash, prevented watchdog DB fake closes (`CRITICAL_ALERT`), and raised `ValueError` on missing limit reference price.
- **Upstox & Dhan `LOCAL_DIRECT` Parity:** Completed local direct `place_order` (₹0.05 tick rounding, limit protection, freeze slicing, fill polling, optional SL leg) and `modify_order`.
- **Duplicate-SELL & Race Guards:** Broker REST services throw on HTTP errors, `getOrderOutcome` handles `PARTIAL`/mixed slices + `upstoxService.getOrders()`, `LIVE→PAPER` switches preserve real broker exits, 60s `recentlyClosedTradeIds` prevents resurrection, `proplus_pending_live_trade` checkpoints crash recovery, and trailing SL tracks confirmed `brokerStopLoss`.
- **Local Sahi Candles & Feed Hardening:** Added local Sahi `get_candles` / `get_quotes` / `get_option_chain` (incl. `NIFTY 50` spot ID `10854` and cached `/resolve-symbol` lookup), `SystemFeedConfig("primary")` DB fallback, accurate `v3_feed.is_healthy` WS status, `feed_connected`/`feed_source` UI display, Upstox `_is_jwt_expired()` bootstrap guard, and 60s 401/403 backoff.
- **Static IP & IPv6/CGNAT Guards:** Forced IPv4 (`family: 4`) on desktop broker HTTPS calls, removed silent `localSystemIp` auto-binding, added Pre-Whitelist Confirmation Modal (strict `0..255` + CGNAT `100.64.0.0/10` classifier, 7-day drift banner, Primary+Secondary slots with cooldown countdowns), and labeled Admin Session IPs with an **`IPv6 Dynamic`** warning badge.
- **SEBI Path A White-Box Alignment:** Removed `FORCE_ON` / `FORCE_BOT_ON` / `lock_user_toggle` (emergency Stop Bot Kill-Switch only), stopped DB-only fake force-closes (`PENDING_MANUAL_CLOSE`), converted strategy pushes to opt-in drafts (`STRATEGY_VERSION_AVAILABLE`), added desktop 6 OPS `TokenBucketRateLimiter` + `algo_id` + IPv4-scrubbed `order_audit.jsonl`, removed server static-IP paste instructions, and added SEBI F&O Risk Disclosure + SCORES 2.0 / SMART ODR escalation details.

## [v1.0.17] — 2026-12-23
### Fixed & Improved
- **Local Vault Session Status:** Desktop `getTokenStatus()` / `getBrokerStatus()` read directly from the Local Encrypted Vault (`SAHI`, `UPSTOX`, `DHAN`), eliminating false *"Session Expired"* blockers at startup.
- **Dynamic Sahi Symbol Resolution:** Resolves display labels (e.g. `NIFTY 25000 CE`) to exact spaceless Sahi exchange symbols with live `lot_size`, `tick_size_paise`, and `freeze_quantity` metadata.
- **Atomic SL-LMT Exits & Cancel-Fail Guard:** `TARGET_HIT` atomically converts resting Sahi SL-LMT orders to LMT, and `STOP_LOSS_HIT` cancels first with order-outcome checks to prevent duplicate `SELL` orders.
- **Async Order Fill Confirmation:** Confirms order execution after `POST /v1/orders` before placing the protective SL-LMT leg.
- **Multi-Slice Partial Fill Recovery:** Preserves already-filled slices (`status: PARTIAL`) if a subsequent slice fails.
- **Cross-Account Isolation & Journal Integrity:** Removed cross-account credential fallbacks across reconcilers and watchdog; local execution sync merges `analysis_payload` / `audit_tags` without reopening `CLOSED` trades.
- **Connectivity:** Updated desktop API endpoint to restore login, Google SSO, and in-app updates.

## [v1.0.16] — 2026-12-22
### Fixed
- **Sahi v1 Schema Alignment (`sahiapi v0.5.0`):** Strictly omits `trigger_price` on `MKT`/`LMT` orders and `SL-LMT -> LMT` atomic exits, omits `market_protection` on `LMT`/`SL-LMT`, omits `variant` on `MKT`/`SL-MKT`, enforces tick-rounded int paise & NIFTY lot/freeze rules, and parses top-level `orders`/`positions`/`trades` envelopes.
- **Retry Storms & Unhandled Rejections:** Stops the ~15s rejection retry loop, auto-disarms on permanent/4xx/429 rejections, and catches async `executeITMEntry` callback paths.
- **LIVE vs PAPER Isolation:** Separates daily P&L/win-rate metrics by active mode with `Live`/`Demo` badges.
- **Private LAN IP Guard:** Warns if a private router IP (`192.168.x.x`) is entered into the Static IP whitelist field.
- **WebSocket & Backend Resilience:** Fixed Sahi WS `4401`/`4403`/`4429` handling, `Completed` avg-price fallback, and false-positive `STALE` candle logging.

## [v1.0.15] — 2026-12-22
### Fixed
- **Sahi Local Direct Bridge:** Live Sahi (and Upstox) orders, SL-LMT modifications, and cancellations execute directly from your PC/Mac IP via the OS-encrypted Local Vault.
- **Sahi Local Token Mint & Pre-Flight:** Mint Token (TOTP / Regular) and Pre-Flight Check run locally with exact paise rounding and strict 64-bit string IDs.
- **Local Vault Status:** Broker Gateway accurately reflects Local Vault connection status without falling back to stale server tokens.

## [v1.0.14] — 2026-12-22
### Added
- **Desktop Local Direct Bridge + OS-Encrypted Vault (`brokerVault.js`, `localBrokerIpc.js`):** Broker credentials encrypted locally via OS `safeStorage` (machine-bound AES-256-GCM fallback) with pre-order IP guard.
- **White / Light Mode Overhaul & Dynamic Chart Canvas:** High-contrast daylight mode across Profile, FAQ, Broker Gateway, Wallet, Trade Journal, and Option Chain.
- **Broker-Style Option Chain ITM Shading:** Soft green wash on ITM Calls, soft rose wash on ITM Puts, and live Spot boundary line.
- **Upgraded Admin Telemetry & Diagnostics:** Per-user System Info & Application Logs Console with secret scrubbing and Patch Report export.

### Fixed
- **Live Capital Guard `₹0` Race:** Retries live margin refresh once before blocking an order and prevents transient `0` responses from overwriting valid cached margin.
- **Sahi WebSocket Silent-Stall Watchdog:** Detects silent connections during market hours (`>15s` force resubscribe, `>30s` clean reconnect).
- **Trade-Contract Integrity Guard & Override Sync:** Stamps exit payloads strictly with the trade contract identity and keeps per-user `lot_size × default_lots`, `target_pts`, and `stop_loss_pts` synced.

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
