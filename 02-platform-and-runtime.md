# 02 — Platform & Runtime

The `internal/platform` layer is the machinery that hosts the business modules:
a dependency container, a module registry/lifecycle, an HTTP router, and a
server with graceful shutdown. Modules plug into it; it knows nothing about any
specific module's domain.

```
internal/platform/
  registry/   dependencies.go · module.go · registry.go
  router/     router.go
  server/     server.go
```

## 2.1 The `Module` contract

Every business module implements `registry.Module`
(`internal/platform/registry/module.go`):

```go
type Module interface {
    Name() string                                            // → /api/v1/{name}
    Initialize(ctx context.Context, deps *Dependencies) error
    RegisterRoutes(router *gin.RouterGroup)                  // prefixed with /api/v1/{name}
    RegisterWorkers(ctx context.Context) error               // background goroutines (optional)
    Health(ctx context.Context) error                        // surfaced by /health
    Shutdown(ctx context.Context) error
}
```

Modules additionally (and outside this interface) expose **ports** for
cross-module use via a `Port()` method and accept other modules' ports via
`Set*Port()` methods. Those are called by `main.go`, not by the registry — see
[03](03-cross-module-architecture.md).

## 2.2 Dependencies container (the DI root)

`registry.Dependencies` (`dependencies.go`) is the single struct passed to every
module's `Initialize`. It carries shared, process-wide resources:

```go
type Dependencies struct {
    Config       *config.Config
    DB           *gorm.DB           // ops_db (read/write)
    TimescaleDB  *gorm.DB           // energy_db (read-only)
    Logger       *zap.Logger
    TokenManager *crypto.TokenManager
    EventBus     *events.EventBus
    BaseCache    *cache.Cache
    EmailSender  notification.EmailSender   // SMTP
    StorageClient *storage.Client           // GCS — nil if unconfigured
    DriveClient   *gdrive.Client            // Google Drive — nil if unconfigured

    // Cross-module ports populated *during* Initialize by the owning module:
    NotificationPort ports.NotificationPort  // set by notifications
    ActivityPort     ports.ActivityPort      // set by activity
    EventLogPort     ports.EventLogPort       // set by customer
}
```

Two things to note:

- `StorageClient` and `DriveClient` degrade gracefully: if GCS/Drive aren't
  configured, the clients are `nil` and the features that need them are simply
  not wired (e.g. the Drive route group is not registered).
- `NotificationPort`, `ActivityPort`, and `EventLogPort` are *populated into the
  container* by their owning modules at `Initialize` time, so later-initialised
  modules can pick them up directly. This is why module **registration order**
  matters (§2.5).

## 2.3 Registry & lifecycle

`registry.Registry` (`registry.go`) holds the ordered list of modules and drives
their lifecycle:

- `Register(m)` — append a module (order preserved).
- `InitializeAll(ctx)` — call `Initialize` on each in registration order;
  any error aborts startup.
- `RegisterAllRoutes(router)` — group each module under `/api/v1/{name}` and
  call its `RegisterRoutes`.
- `StartWorkers(ctx)` — call each module's `RegisterWorkers`; a worker failure
  is logged but does not abort the others.
- `HealthCheck(ctx)` — aggregate module `Health` for the `/health` endpoint.
- `ShutdownAll(ctx)` — call `Shutdown` in **reverse** registration order.
- `GetModule(name)` — fetch a module by name (used by `main.go` for port wiring).

## 2.4 Router & server

`router.Setup` (`router/router.go`) builds the Gin engine:

1. Sets release mode when `env == "production"`.
2. Applies the global middleware chain, in order:
   `RequestID → Recovery → Logger → CORS` (all from `internal/shared/http`).
3. Registers `GET /health` (module health aggregate) and `GET /` (service info).
4. Delegates `/api/v1/*` to `registry.RegisterAllRoutes`.

Authentication and authorization middleware are **not** global — each module
applies `AuthMiddleware` and `RequirePermission`/`RequireRole`/`RequireAnyPermission`
to its own route groups. This keeps public routes (login, OAuth callback,
Facebook webhook, SSE ticket exchange) un-gated while everything else is
protected. See [04 §HTTP middleware](04-shared-infrastructure.md#46-http--middleware).

`server.Server` (`server/server.go`) wraps `http.Server` with configurable
read/write/shutdown timeouts and handles SIGINT/SIGTERM for graceful connection
draining.

## 2.5 Startup sequence (`cmd/api/main.go`)

The order here is load-bearing; the comments in `main.go` call it out explicitly.

```
1.  config.LoadWithSecretManager(ctx)        # env vars + GCP Secret Manager
2.  logger.ForEnvironment(env)
3.  time.Local = Asia/Ho_Chi_Minh            # global timezone pin
4.  initializePostgreSQL  → deps.DB          # ops_db
5.  initializeTimescaleDB → deps.TimescaleDB # energy_db (read-only)
6.  cache.NewDefault()    → deps.BaseCache   # in-process LRU
7.  notification.NewSMTPEmailSender(...)     → deps.EmailSender
8.  registry.NewDependencies(...)            # build the DI container
9.  storage.New(ctx)                         → deps.StorageClient  (optional)
10. gdrive.New(ctx)                          → deps.DriveClient    (optional)
11. reg.Register(...) in THIS order:
        notifications, activity,             # first — they publish ports into deps
        iam, energy, customer, billing,
        cache, analytics
12. reg.InitializeAll(ctx)                   # each module builds repos/services/handlers
13. CROSS-MODULE PORT WIRING (see below)
14. reg.StartWorkers(ctx)                    # audit batch writer, Tuya consumer,
                                             # activity overdue sweep, FB lead poller, etc.
15. router.Setup(...) → server.New(...).Run()
16. on signal: reg.ShutdownAll(ctx)          # reverse order; flush batch writers
```

### Why notifications & activity register first

`notifications.Initialize` sets `deps.NotificationPort = m.svc`, and
`activity.Initialize` sets `deps.ActivityPort = m.svc`. Because they run before
`iam/energy/customer/billing`, those later modules can read the populated ports
straight out of `deps` during their own `Initialize` (e.g. the customer module's
lead/deal services pick up `deps.NotificationPort` and `deps.ActivityPort`).

### Cross-module port wiring (step 13)

After all modules are initialised, `main.go` fetches each module via
`reg.GetModule(name)`, type-asserts it, and connects the composite ports:

```go
customerPort := custMod.Port()            // CustomerLookup, StationOwnership, CustomerStationMapper
energyPort   := energyMod.Port()          // StationLookup, DeviceDataLookup
iamPort      := iamMod.Port()             // UserLookup

iamMod.SetCustomerPort(customerPort)      // IAM can look up customers
energyMod.SetCustomerPort(customerPort)   // energy enforces customer ownership + fleet maps
custMod.SetEnergyPort(energyPort)         // customer reads station/device health
billingMod.SetEnergyPort(energyPort)      // invoices read station info
custMod.SetIAMPort(iamPort)               // customer resolves user names

activityMod.SetUserLookup(iamPort.UserLookup)             // validate assignees
activityMod.SetEventLogPort(custMod.EventLogPort())        // write to shared event_log
activityMod.SetEntityLookup(custMod.ActivityEntityLookup())// enrich inbox with lead/deal names
```

This block is the **single, explicit map of inter-module dependencies**. If you
want to understand "who calls whom," read it. The full catalog of port
interfaces is in [03](03-cross-module-architecture.md).

## 2.6 Health & shutdown

- `/health` returns `200 {status:"healthy"}` when every module's `Health`
  passes, else `503`. Most modules implement `Health` as a DB ping (ops_db for
  ops modules, energy_db for energy).
- On shutdown, modules are torn down in reverse order. The IAM module's
  `Shutdown` flushes and stops the audit **batch writer** so buffered audit logs
  aren't lost (see [04 §batch](04-shared-infrastructure.md#48-batch)).

Continue to [03 — Cross-Module Architecture](03-cross-module-architecture.md).
