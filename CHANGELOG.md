# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.6.0] - 2026-12-17

### Added
- News and disclosure: optional `from` and `to` on the news and disclosure params (`YYYY-MM-DD`, WIB, inclusive) to filter by date range, up to 2 years back.

### Removed
- Financial statement, financial statement chart, keystat, keystat chart and flow of funds: `FinancialStatementType::Q4`. The API supports `FY`, `Q` and `Q1`–`Q3` only.

### Changed
- Regenerated from the latest OpenAPI spec. Documentation only:
  - Financial statement, keystat and their charts: `limit` defaults to 2 for `FY` and `Q1`–`Q3` (max 2, last 2 years); `type=Q` keeps default and max 8.
  - Running trade: `limit` allows up to 1000 rows per page (was 500); today's complete data is available from 18:00 WIB.
  - Shareholder KSEI, shareholder classification and free float: `range` is at most 24 months (was 36).
  - Price seasonality: `range` is effectively capped at 2 years.
  - News, disclosure, suspend, UMA, calendar and broker/stock summaries: data is limited to the last 2 years.
- Realtime endpoints are now marked with an OpenAPI badge instead of a `[REALTIME]` summary prefix; their cache tier is unchanged.

## [2.5.0] - 2026-12-04

### Added
- Realtime `trades` channel: `Trade::$board` (`RG` regular, `NG` negotiated, `TN` cash). Negotiated and cash trades are now streamed under the normal stock code.

### Changed
- Realtime `trades` channel: `Trade::$side` is now `?string` for `NG` and `TN` trades, which have no aggressor side.
- Regenerated from the latest OpenAPI spec. Documentation only, no API or signature changes:
  - Running trade, large orders, footprint, candle brokers, momentum chart, intraday inventory chart, sankey chart, price table and time table: `date` is limited to the last 3 months; older dates are rejected with 422.
  - Multi timeframe chart: stocks only (index codes are no longer documented); history limits are now `1` = 1 month, `5` = 2 months, `15` = 4 months, `30` = 6 months, `60` = 12 months, `D`/`W`/`M` = 24 months.
  - Time table: `range` is at most 60 minutes (was 365).

## [2.4.0] - 2026-11-28

### Added
- `analysis.getLargeOrders` (`GET /analysis/large-orders/{code}`, realtime): the day's largest aggressor orders (up to 300) with side, lot, value, VWAP, trade count, broker and foreign flag.
- `analysis.getFootprint` (`GET /analysis/footprint/{code}`, realtime): volume per minute per price, split by aggressor side.
- `analysis.getCandleBrokers` (`GET /analysis/candle-brokers/{code}`): aggressive and passive brokers, net per broker and foreign lots for a time window of up to 1 hour.
- Types: `LargeOrdersResponse`, `FootprintResponse`, `CandleBrokersResponse` and their nested models.

### Changed
- `analysis.getStockRunningTrade`: `limit` now allows at most 500 rows per page (was 1000).
- Batch order book: `time` accepts `HH:mm:ss` as well as `HH:mm`; the nearest snapshot on that date is returned.

## [2.3.0] - 2026-11-24

### Added
- Realtime: `subscribeStock(array $codes)` (stock quote: OHLC, volume, value, freq, IEP/IEV; max 50 codes) and
  `subscribeIndex(?array $codes = null)` (index quotes, every index when `null`; max 100 codes), delivered as
  `StockMessage` / `IndexMessage` to the new `onStock()` / `onIndex()` callbacks. `unsubscribe()` accepts the
  `stock` and `index` channels; both are replayed after reconnect.

## [2.2.0] - 2026-11-15

### Added
- `Invezgo\Webhook\Webhook::verify($rawBody, $headers, $secret, $tolerance = 300)`: verifies `X-Invezgo-Timestamp`
  and the HMAC-SHA256 `X-Invezgo-Signature` (constant-time), returns a `WebhookEvent` with `name()` and
  `typedData()` (`UpdateData`, `AlertTriggeredData`, `AlertDisabledData`, `PingData`, `QuotaData`);
  `Webhook::parse()` for already-verified bodies; `WebhookVerificationException` (`reason`: `timestamp`,
  `signature`, `payload`). No new dependency.
- `$client->realtime()` / `Invezgo\Realtime\RealtimeClient`: WebSocket client for real-time trades and order book
  (Elite plan, beta) with blocking `run()`, callbacks, subscription replay and auto-reconnect with backoff.
  Requires the optional package `phrity/websocket` (^3.0, listed under `suggest`).

## [2.1.0] - 2026-11-11

Regenerated from the latest OpenAPI spec (Invezgo API 1.2, 109 endpoints).

### Added
- `$client->analysis->getFlowOfFunds($code, ...)`: Flow of Funds (revenue → profit flow per period, with nodes, links and bridge) for `/analysis/flow-of-funds/{code}`.
- `$client->analysis->getFreeFloat($code, ...)`: free float composition over time for `/analysis/free-float/{code}`.
- `type` filter on `$client->analysis->getDisclosure` (30 disclosure categories, enum `Invezgo\Enum\DisclosureType`).
- `id` field on disclosure items; `foreign_*` breakdown fields on shareholder classification and classify-table responses.

### Changed
- Screener and alert `formula` now accepts up to 2048 characters.
- Order book `time` accepts `HH:mm:ss` as well as `HH:mm`.
- Usage logs `limit` maximum raised to 520000.

## [2.0.0] - 2026-10-27

Complete rewrite generated from the official Invezgo OpenAPI specification (API 1.2). **Breaking release** —
see [Migrating from 1.x](#migrating-from-1x).

### Added
- All 107 official endpoints, grouped as `$client->analysis`, `batch`, `search`, `screener`, `usage`,
  `watchlists`, `journals`, `portfolios`, `alerts`, `posts`, `trades`.
- Fully typed, immutable response models (`Invezgo\Model\*`, `public readonly`, PHPDoc generics, `fromArray()`,
  `toArray()`, `JsonSerializable`), typed request models and backed enums (`Invezgo\Enum\*`, strings also accepted).
- In-memory LRU cache, enabled by default: GET responses keyed by canonical path + query, `ttl` 60 s,
  `realtimeTtl` 5 s for realtime endpoints, bounded by `maxEntries` (1000) and `maxBytes` (32 MiB); successful
  mutations purge personal data; `clearCache()`.
- `additionalApiKeys`: automatic rotation to the next key on HTTP 429 (per-endpoint minute limit or monthly quota),
  honouring `Retry-After` / `X-RateLimit-Reset`.
- Exceptions per status: `ValidationException`, `AuthenticationException`, `PaymentRequiredException`,
  `NotFoundException`, `RateLimitException` (`retryAfter`, `limit`, `remaining`, `reset`, `quotaExceeded`),
  `ServerException`, `ConnectionException`, all extending `InvezgoException`.
- Generated reference `docs/API.md`, PHPUnit test suite, PHPStan level 8.

### Changed
- Requires PHP 8.1+ and Guzzle 7.
- Resources are properties (`$client->analysis`) instead of methods (`$client->analysis()`).
- Method names follow the API reference (e.g. `information()` → `getInformation()`), query parameters are
  named arguments, responses are models instead of arrays.

### Removed
- `AiService`, `ProfileService`, `MembershipService`, `RecommendationService`, `HealthService` and journal file
  extraction (not part of the official API).

### Migrating from 1.x

| 1.x | 2.0 |
|---|---|
| PHP 7.4+ | PHP 8.1+ |
| `$client->analysis()->getStockList()` | `$client->analysis->getStockList()` (resources are properties) |
| Responses are arrays | Responses are typed models; call `toArray()` for an array |
| `information('BBCA')`, `topChange($date)`, ... | `getInformation('BBCA')`, `getTopChange(date: $date)`; names follow [docs/API.md](docs/API.md) |
| Positional query parameters | Named arguments, e.g. `from: '2024-12-01'` |
| `new InvezgoClient($key, $baseUrl)` | `new InvezgoClient($key, baseUrl: $baseUrl)` |
| No cache or key rotation | LRU cache enabled by default, `additionalApiKeys` |
| `AiService`, `ProfileService`, `MembershipService`, `RecommendationService`, `HealthService` | Removed (not part of the official API) |

Personal resource methods: `watchlists->list/add/update/updateNote/delete/listGroups/addGroup/updateGroup/deleteGroup`,
`journals->list/add/delete/getSummary`, `portfolios->list/getSummary`, `trades->list/delete/getSummary/getSummaryChart/updateNote`,
`alerts->list/create/update/delete/test`, `screener->screen/list/save/update/delete`.

## [1.0.0] - 2024-12-30

### Added
- Initial release of Invezgo PHP SDK
- Full API coverage for all endpoints
- AnalysisService with all stock analysis endpoints
- WatchlistsService for personal watchlist management
- JournalsService for journal transaction management
- PortfoliosService for portfolio management
- AiService for AI-powered analysis
- SearchService for searching stocks and users
- ProfileService for user profile operations
- MembershipService for subscription management
- PostsService for posts and content
- RecommendationService for user recommendations
- TradesService for realized trades management
- ScreenerService for stock screening
- HealthService for API health checks
- Comprehensive exception handling
- Laravel integration support
- Full documentation and examples

