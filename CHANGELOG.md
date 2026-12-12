# Changelog

## v1.1.0 — 2026-12-12

### Cloudflare Worker & Calendar Engine
- **Stale-cache self-healing & honest failure reporting**: `GET /events` and `GET /calendar` now trigger a live refresh whenever cached data is older than 2 hours or has rolled across midnight in the configured timezone, and return `502`/`503` if that refresh fails instead of serving multi-day-old calendars as today.
- **Deterministic sync timestamps**: Replaced per-request mutating `"X min ago"` labels with deterministic local sync timestamps (`Sat 11:30 AM`) so TRMNL skips redundant battery-draining renders when calendar data has not changed and accurately detects stalled syncs.
- **Cross-feed duplicate suppression**: Deduplicates identical events shared across subscribed feeds with different `UID`s (matching normalized title, all-day flag, and start/end range).
- **Fault-isolated `VEVENT` parsing**: Malformed or unparseable individual `VEVENT` entries are logged and skipped instead of failing the entire calendar sync.
- **CalDAV timeout & Workers runtime hardening**: Fixed a missing `await` before `clearTimeout` in `fetchCalDavIcsFeeds`, increased default `FETCH_TIMEOUT_MS` to `20000`, removed cross-request global promise state, switched bearer-token checks to constant-time SHA-256 comparison, and enabled Workers Logs + Traces in `wrangler.toml`.

### TRMNL Liquid Templates
- **Responsive TRMNL X + TRMNL OG layouts**: Updated `trmnl/fastmail-calendar-x.liquid` and `trmnl/daily-agenda-half-x.liquid` to use `data-list-max-height="auto"`, top-aligned columns, 2-line event title clamping, and device-tier CSS variables supporting both 4-bit **TRMNL X** (`1872×1404` / `1040×780` logical) and 1-bit/2-bit **TRMNL OG** (`800×480`) without top or bottom clipping.
- **Bit-depth contrast tuning**: Smooth 4-bit grayscale fills with left accent stripes on TRMNL X, paired with crisp non-dithered pure black-on-white borders and text on 1-bit/2-bit TRMNL OG displays.
- **Added Half Horizontal & Quadrant templates**: Added `trmnl/half-horizontal-x.liquid` (2-day Today + Tomorrow split) and `trmnl/quadrant-x.liquid` (compact Today card) so all four TRMNL plugin sizes are supported.

## v1.0.0 — 2026-06-05

- Initial Fastmail CalDAV and ICS calendar normalization service for TRMNL with Cloudflare Workers + KV caching, Node/Docker support, recurrence expansion, and week-grid / agenda Liquid templates.
