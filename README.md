# SmartSolarCore — Backend Architecture Documentation

**Status:** Consolidated reference (supersedes `docs/MAIN_APPLICATION_ARCHITECTURE.md` and the per-module docs under `docs/modules/`)
**Last reviewed:** 2026-06-02
**Scope:** Backend only (Go). The React frontend is documented separately.

---

## What this is

SmartSolarCore is the Go backend for **SmartSolar**, a B2B "solar-as-a-service"
platform operating in Vietnam. It is a **modular monolith**: one deployable
binary (`cmd/api`) composed of independent business modules that share a common
platform and infrastructure layer. A second binary (`cmd/pipeline`) runs the
energy data-ingestion ETL as scheduled Cloud Run jobs.

The platform serves two audiences through one API:

- **Staff** — internal CRM (leads/deals), ERP (contracts, installations,
  invoicing), and fleet energy operations.
- **Customers** — a self-service portal showing their own savings, invoices,
  and energy monitoring.

## How to read these docs

Start at the top and go down; each document assumes the previous ones.

| # | Document | What it covers |
|---|----------|----------------|
| 01 | [System Overview](01-system-overview.md) | Product context, the modular-monolith shape, dual-database strategy, tech stack, deployment topology |
| 02 | [Platform & Runtime](02-platform-and-runtime.md) | `cmd/api` startup, the `Module` interface, the registry / DI container, router, server, lifecycle and init ordering |
| 03 | [Cross-Module Architecture](03-cross-module-architecture.md) | The **Ports** pattern (synchronous), the **EventBus** (asynchronous), the full port catalog, the event catalog, and the wiring map |
| 04 | [Shared Infrastructure](04-shared-infrastructure.md) | Every package under `internal/shared/`: auth/crypto, cache, errors, validator, HTTP middleware, worker, batch, realtime/SSE, email, GCS storage, Google Drive, database, config, logging |
| 05 | [Data Pipeline](05-data-pipeline.md) | `cmd/pipeline` ETL: provider readers, runners, DQ checks, normalization, validation, batch writing to TimescaleDB; the in-app Tuya realtime consumer |

### Module references

Each module gets a focused doc covering its purpose, domain entities, key
services, route groups, the ports it provides/consumes, and its workers.

| Module | Doc | Responsibility |
|--------|-----|----------------|
| IAM | [modules/iam.md](modules/iam.md) | Users, roles, permissions, JWT auth, Google OAuth, audit logs, departments |
| Energy | [modules/energy.md](modules/energy.md) | Stations, devices, providers, time-series reads, savings, fleet analytics, Tuya realtime |
| Customer | [modules/customer.md](modules/customer.md) | The CRM+ERP core: leads, deals (3 pipelines), customers, contracts, installations, EVN pricing, EPC partners, Facebook lead ingestion, Drive |
| Billing | [modules/billing.md](modules/billing.md) | Invoices, invoice analytics, payments, bank accounts |
| Activity | [modules/activity.md](modules/activity.md) | CRM activity log (calls/meetings/tasks), inbox, my-tasks, overdue sweep |
| Notifications | [modules/notifications.md](modules/notifications.md) | In-app notifications, SSE delivery, Postgres LISTEN/NOTIFY fan-out |
| Analytics | [modules/analytics.md](modules/analytics.md) | Google Analytics 4 reporting (admin) |
| Cache | [modules/cache.md](modules/cache.md) | Admin inspection/invalidation of the in-process cache + TimescaleDB compression stats |

---

## Architecture in one diagram

```
                       ┌──────────────────────────────────────────────┐
   HTTP clients ─────► │  cmd/api  (Gin :8080)                         │
   (web staff +        │  RequestID → Recovery → Logger → CORS         │
    customer portal)   └───────────────────────┬──────────────────────┘
                                                │  /api/v1/{module}
        ┌───────────────────────────────────────┼───────────────────────────────────────┐
        ▼              ▼            ▼             ▼            ▼           ▼        ▼        ▼
   notifications   activity      iam          energy      customer    billing  cache  analytics
        │              │           │             │            │           │
        └──────────────┴───────────┴─────────────┴────────────┴───────────┘
                                    │
            two coupling mechanisms │
            ┌───────────────────────┴────────────────────────┐
            ▼                                                 ▼
   Ports (synchronous, in-process interfaces)         EventBus (async pub/sub)
   wired in main.go after init                        e.g. user.status.changed
            │
   ┌────────┴─────────────────────────────────────────────────────────┐
   │ Shared infrastructure (internal/shared)                           │
   │ crypto/JWT · cache · errors · validator · http/middleware ·       │
   │ worker · batch · realtime/SSE · notification/SMTP · storage/GCS · │
   │ gdrive · database · config · logger · events · ports             │
   └────────┬──────────────────────────────────────────┬───────────────┘
            ▼                                            ▼
     PostgreSQL (ops_db, read/write)            TimescaleDB (energy_db, read-only)
     users, customers, leads, deals,            stations, devices, inverter_data ⊞,
     contracts, invoices, notifications,        station_data ⊞, meter_energy_stats ⊞
     activities, event_log                      (⊞ = hypertable / continuous aggregates)
                                                         ▲
                                                         │ writes
                              ┌──────────────────────────┴───────────────────────────┐
                              │ cmd/pipeline (Cloud Run jobs, scheduled)              │
                              │ readers: NewGelex, VSEE, SolisCloud, Deye, Solarman,  │
                              │          Sungrow → DQ → normalize → validate → batch  │
                              └───────────────────────────────────────────────────────┘
```

---

## Conventions used across these docs

- **Permission format** is `resource.action` (e.g. `customers.create`,
  `deals.approval.approve`). Routes are guarded by `RequirePermission` /
  `RequireAnyPermission`; `admin` role bypasses permission checks.
- **Cross-module calls** never import another module's package directly. They
  go through `internal/shared/ports` interfaces (synchronous) or the
  `EventBus` (asynchronous). See [03](03-cross-module-architecture.md).
- **Two databases.** Operational data lives in PostgreSQL (`ops_db`); all
  time-series energy data lives in TimescaleDB (`energy_db`) and is **read-only**
  from the API. Cross-database links are UUID fields with no FK constraints.
- Timezone is fixed to `Asia/Ho_Chi_Minh` at process start.
```
