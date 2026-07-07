# 04 — Shared Infrastructure

`internal/shared` holds everything cross-cutting: the runtime resources modules
depend on, and the cross-module contracts (`ports`, covered in
[03](03-cross-module-architecture.md)). Nothing here knows about a specific
business domain.

```
internal/shared/
  config/   crypto/   database/   cache/   errors/   validator/
  http/ (+ middleware/)   events/   ports/
  worker/   batch/   realtime/   notification/   storage/   gdrive/
  logger/   alert/   constant/   context/   utils/
```

## 4.1 config

`config.Config` is a typed tree loaded by `LoadWithSecretManager(ctx)`:
environment variables first (`godotenv` for local `.env`), then GCP Secret
Manager overrides in production. Sections:

`Server`, `Database` (ops_db), `Timescale` (energy_db), `Logging`, `JWT`,
`Security` (bcrypt cost), `CORS`, `OAuth.Google`, `Email` (SMTP), `Google`
(Geocoding API key, GA4 property ID), `GCSBuckets` (installations / user-avatars
/ objects), `Tuya` (IoT Pulsar creds), `Facebook` (Lead Ads webhook creds).

Feature toggles are derived from presence of credentials, e.g.
`Facebook.Enabled` is true only when `FACEBOOK_VERIFY_TOKEN` is set, `Tuya.Enabled`
only when both access ID and key are set. `cfg.IsDevelopment()` gates dev-only
behaviour (verbose GORM logging, automatic permission scan). See
`docs/HowSecretWorks.md` for the secret-resolution mechanism.

## 4.2 crypto (auth primitives)

- `jwt.go` — `TokenManager`: issues and validates HS256 access/refresh tokens.
  Access-token `Claims` carry `UserID`, `Email`, `Roles`, `Permissions`, and a
  `TokenType` discriminator. Used by `AuthMiddleware` and the IAM auth service.
- `hash.go` — bcrypt password hashing/verification (cost from `Security.BcryptCost`).
- `password_generator.go` — random password generation (admin reset / customer-user creation).

## 4.3 database

`NewPostgres(cfg)` and `NewTimescaleDB(cfg)` open GORM connections with pool
limits (`MaxOpenConns`/`MaxIdleConns`/`ConnMaxLifetime`) and environment-aware
log levels. `Close(db)` for shutdown. The TimescaleDB connection is used
read-only by the energy module.

## 4.4 cache

A pluggable cache abstraction with an in-memory LRU implementation. Key files:

- `cache.go` — the `Cache` interface (get/set/delete, batch ops, TTL, stats).
- `memory.go` — thread-safe LRU with TTL and a background cleanup goroutine;
  `NewDefault()` is the process cache (used as `deps.BaseCache`).
- `inspectable.go` — `InspectableCache`, an extended interface exposing key
  listing, per-prefix stats, and inspection. The **cache module** type-asserts
  `BaseCache` to this to power its admin endpoints.
- `keys.go` — central cache-key builders (consistent `resource:id:...` naming).
- `typed.go` — generics helper for type-safe get/set.
- `ttl.go`, `query.go`, `prefix_stats_test.go` — TTL helpers, query-result
  caching, prefix statistics.

The cache also backs **auth** (token/permission caching in `AuthMiddleware`),
**rate limiting**, and **SSE tickets** — so it is security-relevant, not just a
performance optimisation.

## 4.5 errors

`AppError{Code, Message, Err, Details}` with an `ErrorCode` → HTTP-status map.
Constructors (`NewValidationError`, `NewNotFoundError`, `NewUnauthorizedError`,
`NewForbiddenError`, `NewConflictError`, `NewInternalError`, `NewBadRequestError`),
`Wrap`, and `Is`. `HandleError(c, err)` converts any error into the standard JSON
error envelope, attaches the request ID, and logs at the right level (5xx →
error, 4xx → warn). Repositories return raw/gorm errors; services translate to
`AppError`; handlers call `HandleError`.

## 4.6 http + middleware

`internal/shared/http`:

- `middleware.go` — the **global** chain: `RequestID`, `Recovery` (panic →
  500 + stack log), `Logger` (structured request log), `CORS`.
- `request.go` — binding/parsing helpers: pagination (default 20, capped),
  UUID/int/time params, `GetUserID`, `BindJSON` (binds + validates).
- `response.go` — response envelopes: `Success`, `Created`, `NoContent`,
  `Paginated`, `Message`.
- `RateLimitOnFailure(...)` + `RateLimitByIP` — cache-backed rate limiting
  (e.g. login is limited to 5 failures/min/IP).

`internal/shared/http/middleware`:

- `auth.go` — `AuthMiddleware(tokenManager, logger, cache)` validates the
  `Bearer` JWT and populates `user_id`, `email`, `roles`, `permissions` into the
  Gin context (with cache assistance). `SSETicketMiddleware(cache, logger)`
  authenticates SSE connections via a short-lived ticket (because `EventSource`
  cannot send an `Authorization` header) — the ticket is minted at
  `POST /iam/sse-ticket` behind normal JWT auth.
- `permission.go` — `RequirePermission(resource, action, logger)`,
  `RequireAnyPermission([]string, logger)` (OR semantics), `RequireRole(role,
  logger)`. The `admin` role bypasses permission checks.

This is why some routes use `RequireAnyPermission(["energy.read",
"customer_portal.read"])`: the same endpoint serves staff *and* the customer
portal, with handler-level ownership checks scoping a customer to their own data.

## 4.7 worker

Lightweight scheduled-goroutine helpers, all panic-safe (`runSafe`) and
context-cancellable:

- `RunEvery(ctx, logger, name, interval, fn)` — fixed-interval ticker.
- `RunAtHour(ctx, logger, name, hour, fn)` — daily at a given hour
  (Asia/Ho_Chi_Minh).
- `RunAtMidnight(ctx, logger, name, fn)`.

Used for the activity overdue sweep (every 10m), the energy health-coefficient
check (daily at 01:00), and the Facebook lead poller (every 6h).

## 4.8 batch

`batch.Writer[T]` — a generic, buffered, asynchronous batch writer. Items are
`Send`-ed to a channel and flushed to a `flushFn` either when `BatchSize` is
reached or every `FlushInterval`. `Config` controls `Name`, `BatchSize`,
`FlushInterval`, `ChannelSize`, and `DropOnFull`. `Start(ctx)` launches the
drain loop; `Stop()` flushes and stops (called from module `Shutdown`).

Primary use: **IAM audit logs** (`batch.New[*domain.AuditLog]`, 50/10s) so audit
writes don't add latency to every request and don't hammer the DB.

## 4.9 realtime

`realtime.SSEHub` — an in-process Server-Sent-Events fan-out keyed by an
external ID (e.g. user ID or device ID). `Subscribe(externalID)` returns a
receive channel + cancel func; `Broadcast(externalID, data)` pushes bytes to all
subscribers for that key. Used by the **energy** module's Tuya realtime stream.
(The notifications module has its own hub, `service.NotificationHub`, with the
same shape — see its module doc.)

## 4.10 notification (email)

`notification.EmailSender` with an SMTP implementation
(`NewSMTPEmailSender(cfg.Email, logger)`) and templated emails
(`RegisterDefaultTemplates`). Injected as `deps.EmailSender`; consumed by the
billing module for invoice reminders. Distinct from the **notifications module**,
which handles in-app/SSE notifications.

## 4.11 storage (GCS) & gdrive (Google Drive)

- `storage.Client` — Google Cloud Storage uploads (installation photos, user
  avatars, generic stored objects). Bucket names come from `cfg.GCSBuckets`.
  Optional: `nil` if GCS isn't configured.
- `gdrive.Client` — Google Drive folder browsing, folder auto-creation, and file
  mirroring for CRM documents. Optional: `nil` if Drive isn't configured.

Both degrade gracefully — features depending on them are conditionally wired
(e.g. the customer module only registers `/drive/*` routes and dual-upload when
`DriveClient != nil`).

## 4.12 logger, alert, and the rest

- `logger` — Zap factory (`ForEnvironment(env)` → JSON in prod, console in dev;
  `Sync`).
- `alert` — `AlertSender` interface + `Alert`/`AlertType` types for operational
  alerting hooks.
- `constant`, `context`, `utils` — shared constants, context-key helpers, and
  small utilities.
- `validator` — wraps `go-playground/validator/v10`, rewrites field names to
  their JSON tags, and emits errors as a `VALIDATION_ERROR` `AppError` with a
  per-field detail list.

Continue to [05 — Data Pipeline](05-data-pipeline.md).
