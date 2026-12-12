# Fastmail TRMNL Calendar

A small TypeScript backend (Cloudflare Workers or Node/Docker) plus responsive TRMNL Liquid templates for displaying Fastmail calendars across **TRMNL X** (`1872×1404` 4-bit grayscale) and **TRMNL OG** (`800×480` 1-bit/2-bit) in Full, Half Horizontal, Half Vertical, and Quadrant layouts.

The preferred source is Fastmail CalDAV: one Fastmail username plus an app-specific password discovers all calendars automatically. Published ICS URLs are still supported as a fallback, but they often work like bearer tokens. Treat all calendar URLs and app passwords as secrets.

## Features

- Discovers and fetches Fastmail calendars via CalDAV (with published ICS URL fallback).
- Parses `VEVENT`, timed events, all-day events, multi-day events, recurrence rules, EXDATE/RECURRENCE-ID overrides, timezones, cancelled events, and fault-isolates malformed `VEVENT` entries so one bad invite cannot break the whole sync.
- Deduplicates events both by `UID` and by matching title + date/time across subscribed feeds.
- Normalizes events into TRMNL-friendly JSON with deterministic sync timestamps (`Sat 11:45 AM`) so unchanged payloads do not trigger redundant e-ink renders.
- Self-heals stale KV caches (>2 hours old or after midnight day rollover) on poll and returns 5xx if live refresh also fails so TRMNL health alerts work reliably.
- Supports `five_day`, `rolling_week`, `work_week`, `three_day`, and `agenda` views, clipping timed events to configurable grid hours and laying overlapping events side-by-side.
- Includes responsive, bit-depth-aware TRMNL Liquid templates for all four layout sizes ([Full](trmnl/fastmail-calendar-x.liquid), [Half Horizontal](trmnl/half-horizontal-x.liquid), [Half Vertical](trmnl/daily-agenda-half-x.liquid), and [Quadrant](trmnl/quadrant-x.liquid)).

## Configuration

Set these environment variables on the backend:

| Variable | Default | Notes |
| --- | --- | --- |
| `SOURCE_MODE` | auto | `caldav` or `ics`. Defaults to `caldav` when Fastmail credentials are present, otherwise `ics`. |
| `FASTMAIL_USERNAME` | required for CalDAV | Full Fastmail username/email address. |
| `FASTMAIL_APP_PASSWORD` | required for CalDAV | Fastmail app-specific password. |
| `CALDAV_SERVER` | `https://caldav.fastmail.com/` | CalDAV endpoint. |
| `CALENDAR_INCLUDE` | empty | Optional comma-separated case-insensitive substrings of calendar names to include. |
| `CALENDAR_EXCLUDE` | empty | Optional comma-separated case-insensitive substrings of calendar names to exclude. |
| `ICS_URLS` | required for ICS mode | Comma-separated published ICS URLs. |
| `CALENDAR_NAMES` | `Calendar 1`, etc. | Comma-separated display names matching `ICS_URLS`. |
| `TIMEZONE` | `America/Denver` | Display timezone. |
| `VIEW_MODE` | `five_day` | `five_day`, `rolling_week`, `work_week`, `three_day`, or `agenda`. |
| `START_HOUR` | `8` | First hour shown in timed grid. |
| `END_HOUR` | `21` | Last hour boundary shown in timed grid. |
| `SHOW_CALENDAR_NAMES` | `true` | Include calendar labels in event blocks. |
| `FREE_BUSY_ONLY` | `false` | Replace event titles with `Busy`. |
| `FETCH_TIMEOUT_MS` | `20000` | CalDAV / per-feed fetch timeout. |
| `PORT` | `3000` | HTTP port. |

The same options can be passed as lowercase query parameters for local testing, for example `?view_mode=three_day&start_hour=7`. Avoid putting real ICS URLs or passwords in query strings for production deployments because URLs are commonly logged by proxies and hosting platforms.

## Run Locally

```sh
npm install
cp .env.example .env
# Edit .env with your Fastmail username and app-specific password.
npm run dev
```

Then poll:

```sh
curl 'http://localhost:3000/events'
```

With query-string calendar config:

```sh
curl 'http://localhost:3000/events?ics_urls=https%3A%2F%2Fexample.com%2Fcalendar.ics&calendar_names=Family'
```

## Docker

```sh
docker build -t fastmail-plugin-trmnl .
docker run --rm -p 3000:3000 \
  -e SOURCE_MODE='caldav' \
  -e FASTMAIL_USERNAME='person@example.com' \
  -e FASTMAIL_APP_PASSWORD='app-specific-password' \
  -e TIMEZONE='America/Denver' \
  fastmail-plugin-trmnl
```

Set the TRMNL private plugin polling URL to:

```text
https://your-service.example.com/events
```

## Cloudflare Workers

Cloudflare Workers are the preferred deployment target for a TRMNL private plugin because the Worker can cache the generated calendar JSON in KV and serve polling requests quickly.

### 1. Create KV

Install dependencies first so the project-local Wrangler CLI is available:

```sh
npm install
```

```sh
npm exec -- wrangler kv namespace create CALENDAR_CACHE
```

Copy the returned namespace id into [wrangler.toml](wrangler.toml):

```toml
[[kv_namespaces]]
binding = "CALENDAR_CACHE"
id = "your-kv-namespace-id"
```

Replace the `CALENDAR_CACHE` `id` in [wrangler.toml](wrangler.toml) with your own KV namespace ID before deploying to your Cloudflare account.

For local Worker development, you can copy the example vars file:

```sh
cp .dev.vars.example .dev.vars
```

Then edit `.dev.vars`. Do not commit `.dev.vars`.

### 2. Configure Secrets

```sh
npm exec -- wrangler secret put FASTMAIL_USERNAME
npm exec -- wrangler secret put FASTMAIL_APP_PASSWORD
npm exec -- wrangler secret put TRMNL_POLLING_TOKEN
npm exec -- wrangler secret put REFRESH_TOKEN
```

Non-secret defaults live in the `[vars]` section of [wrangler.toml](wrangler.toml). You can edit those values directly:

```toml
[vars]
SOURCE_MODE = "caldav"
TIMEZONE = "America/Denver"
VIEW_MODE = "five_day"
START_HOUR = "8"
END_HOUR = "21"
```

Optional CalDAV filters can be set as dashboard variables or secrets:

```sh
npm exec -- wrangler secret put CALENDAR_INCLUDE
npm exec -- wrangler secret put CALENDAR_EXCLUDE
```

For ICS fallback mode, set `SOURCE_MODE = "ics"` and configure these as secrets because ICS URLs often act like bearer tokens:

```sh
npm exec -- wrangler secret put ICS_URLS
npm exec -- wrangler secret put CALENDAR_NAMES
```

For optional webhook push, configure an HTTPS webhook URL:

```sh
npm exec -- wrangler secret put TRMNL_WEBHOOK_URL
```

`TRMNL_WEBHOOK_URL` must use `https://`; HTTP webhook URLs are ignored and recorded as a non-fatal refresh warning.

### 3. Run Worker Locally

```sh
npm run dev:worker
```

In another terminal:

```sh
curl http://localhost:8787/health
curl -H "authorization: bearer <TRMNL_POLLING_TOKEN>" http://localhost:8787/events
curl -X POST -H "authorization: bearer <REFRESH_TOKEN>" http://localhost:8787/refresh
curl -H "authorization: bearer <REFRESH_TOKEN>" http://localhost:8787/status
```

Wrangler does not run cron triggers automatically in normal local dev. To test the scheduled handler:

```sh
npm run dev:worker -- --test-scheduled
curl http://localhost:8787/__scheduled
```

### 4. Deploy

```sh
npm run deploy:worker
```

The Worker exposes:

```text
GET  /events
GET  /calendar
POST /refresh
GET  /health
GET  /status
```

`GET /events` and `GET /calendar` return the cached TRMNL JSON when fresh (≤2 hours old and matching the current calendar day and configuration). When the cache is missing, older than 2 hours, or from a previous day, the Worker attempts a synchronous refresh and returns `502`/`503` if that refresh fails—allowing TRMNL health notifications to alert on persistent upstream failures instead of displaying stale dates. `POST /refresh` performs a manual refresh. `GET /health` returns public cache freshness metadata without error details. `GET /status` requires `REFRESH_TOKEN` and includes sanitized diagnostic details. The scheduled cron in [wrangler.toml](wrangler.toml) refreshes KV every 30 minutes.

### 5. TRMNL Setup

In your TRMNL Private Plugin:

- Strategy: `Polling`
- Polling URL:

```text
https://fastmail-plugin-trmnl.<your-subdomain>.workers.dev/events
```

- Polling Verb: `GET`
- Polling Headers:

```text
authorization=bearer <TRMNL_POLLING_TOKEN>
```

Never put `TRMNL_POLLING_TOKEN`, `REFRESH_TOKEN`, Fastmail credentials, or ICS URLs in the query string.

Paste one of the TRMNL templates into the plugin markup editor and click **Force Refresh**.

- [trmnl/week-grid.liquid](trmnl/week-grid.liquid): compact week grid for the original TRMNL.
- [trmnl/week-grid-x.liquid](trmnl/week-grid-x.liquid): 5-day grid tuned for TRMNL X.
- [trmnl/five-day-list-x.liquid](trmnl/five-day-list-x.liquid): TRMNL-framework-style 5-day list/columns view.
- [trmnl/fastmail-calendar-x.liquid](trmnl/fastmail-calendar-x.liquid): responsive Full layout tuned for primary 4-bit TRMNL X (`1872×1404`) and secondary TRMNL OG (`800×480`), supporting Default Agenda, Week Columns, and Week Grid visual modes.
- [trmnl/half-horizontal-x.liquid](trmnl/half-horizontal-x.liquid): responsive Half Horizontal (`50%` top/bottom split) two-day agenda (`Today` + `Tomorrow`).
- [trmnl/daily-agenda-half-x.liquid](trmnl/daily-agenda-half-x.liquid): responsive Half Vertical (`50%` left/right split) daily agenda showing today only.
- [trmnl/quadrant-x.liquid](trmnl/quadrant-x.liquid): responsive Quadrant (`25%`) compact today card.

Optional: paste [trmnl/form-fields.yml](trmnl/form-fields.yml) into Form Fields to choose a visual mode from TRMNL.

### Optional TRMNL Webhook Push

Polling remains the primary integration. If `TRMNL_WEBHOOK_URL` is set, successful scheduled/manual refreshes also POST:

```json
{ "merge_variables": {} }
```

where `merge_variables` contains the same payload returned by `/events`.

## TRMNL Private Plugin

1. Publish the backend somewhere TRMNL can reach it.
2. Create a TRMNL private plugin that polls the backend JSON endpoint.
3. Paste [trmnl/week-grid.liquid](trmnl/week-grid.liquid) into the plugin markup, use [trmnl/week-grid-x.liquid](trmnl/week-grid-x.liquid) for TRMNL X grid mode, or use [trmnl/fastmail-calendar-x.liquid](trmnl/fastmail-calendar-x.liquid) for a Fastmail Calendar-style TRMNL X template with visual modes.
4. Set the plugin refresh interval to whatever is appropriate for the calendars.

The template avoids client-side JavaScript and expects the backend JSON to provide precomputed day labels, hour markers, event positions, and overlap columns.

## JSON Shape

The `/events` and `/calendar` endpoints return:

```json
{
  "payload_schema_version": 4,
  "synced_at": "2026-12-12T18:30:00Z",
  "synced_label": "Sat 11:30 AM",
  "synced_ago_minutes": 0,
  "source_mode": "caldav",
  "timezone": "America/Denver",
  "view_mode": "five_day",
  "start_hour": 8,
  "end_hour": 21,
  "show_calendar_names": true,
  "free_busy_only": false,
  "day_count": 5,
  "range": {
    "start": "2026-12-12",
    "end": "2026-12-16"
  },
  "hours": [],
  "days": []
}
```

Each day includes `all_day_events` and `timed_events`. Timed events include absolute local start/end timestamps plus `start_minutes`, `end_minutes`, `top_pct`, `height_pct`, `left_pct`, and `width_pct` for Liquid rendering.

## Tests

```sh
npm test
npm run typecheck
```
