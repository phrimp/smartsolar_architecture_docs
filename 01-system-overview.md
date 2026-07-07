# 01 — System Overview

## 1.1 Product context

SmartSolar sells solar energy as a service to Vietnamese SMEs: SmartSolar
finances, installs, and operates rooftop solar; the customer pays for the
energy/savings rather than the hardware. The backend therefore has to span the
entire commercial lifecycle:

1. **Acquire** a prospect → **lead** (CRM).
2. **Qualify and close** → **deal**, moving through sales, multi-party
   approval, and installation pipelines.
3. **Operationalise** → **customer**, **contract**, and one or more
   **installation appendices** (physical sites), each linked to solar
   **stations** and metering **devices**.
4. **Monitor** → ingest time-series energy data from inverters and meters,
   compute production and **savings** (VND).
5. **Bill** → generate **invoices** from production data, record **payments**.
6. **Serve** both internal staff and the customer's own portal from the same API.

The backend is the single source of truth for all of the above except the raw
time-series, which lives in a dedicated TimescaleDB.

## 1.2 Architectural style: modular monolith

The system is a **modular monolith with domain-driven boundaries**. One process
(`cmd/api`) hosts eight business modules. Each module:

- owns its domain entities, persistence, business logic, and HTTP routes;
- is registered with a central **registry** and implements a common `Module`
  lifecycle interface;
- talks to other modules only through **explicit contracts** (`ports`
  interfaces or domain events) — never by importing another module's package.

This buys most of the benefits of microservices (clear ownership, testable
seams, the option to split later) without the operational cost of a distributed
system. The seams are real: cross-module dependencies are visible as port
interfaces wired together in exactly one place (`cmd/api/main.go`).

### The eight modules

| Module | Database | Role |
|--------|----------|------|
| `iam` | ops_db | Identity, RBAC, JWT, OAuth, audit |
| `energy` | energy_db (read) | Stations/devices/providers, time-series reads, analytics, Tuya realtime |
| `customer` | ops_db | CRM (leads/deals) + ERP (customers/contracts/installations/pricing) |
| `billing` | ops_db | Invoices, payments, bank accounts |
| `activity` | ops_db | CRM activity timeline + task inbox |
| `notifications` | ops_db | In-app notifications + SSE push |
| `analytics` | — | GA4 reporting proxy |
| `cache` | — | Admin cache inspection / invalidation |

> Earlier docs described only four modules (iam, energy, customer, billing).
> The four additional modules and the ports-based wiring below are the main
> reasons this consolidated set was written.

## 1.3 Dual-database strategy

| | PostgreSQL `ops_db` | TimescaleDB `energy_db` |
|---|---|---|
| Access from API | Read/write | **Read-only** |
| Holds | users, roles, customers, leads, deals, contracts, installation appendices, invoices, bank accounts, notifications, activities, `event_log` | stations, devices, providers, `inverter_data`, `station_data`, `meter_energy_stats` (hypertables), continuous aggregates |
| Written by | `cmd/api` | `cmd/pipeline` (ETL) + the Tuya consumer |

The energy module reads `energy_db` to power dashboards, savings, and fleet
analytics, but it never writes the time-series — that is the pipeline's job
(see [05](05-data-pipeline.md)). Continuous aggregates and `counter_agg` in
TimescaleDB back the fleet-wide generation endpoints.

Cross-database references (e.g. an installation appendix in `ops_db` pointing at
a station in `energy_db`) are plain UUID columns with no foreign-key
constraints.

## 1.4 Technology stack

| Category | Choice |
|----------|--------|
| Language | Go 1.25 (`go.mod` declares `go 1.25.0`) |
| HTTP | Gin |
| ORM | GORM (`postgres` driver, `datatypes` for JSON/array columns) |
| Databases | PostgreSQL (ops), TimescaleDB (energy) |
| Auth | JWT (`golang-jwt/v5`), bcrypt, Google OAuth 2.0 |
| Validation | `go-playground/validator/v10` |
| Logging | Uber Zap |
| Realtime IoT | Tuya Pulsar SDK (`tuya/tuya-pulsar-sdk-go`) |
| Cloud | GCP: Secret Manager, Cloud SQL, Cloud Run, Cloud Scheduler, GCS, Google Drive API, GA4 Data API |
| Email | SMTP (templated) |
| Scraping | `PuerkitoBio/goquery` (VSEE provider has no API) |

## 1.5 Deployment topology

- **API server** — `cmd/api` containerised and run on Cloud Run; configuration
  comes from environment variables augmented by GCP Secret Manager (see
  `docs/HowSecretWorks.md`).
- **Pipeline** — `cmd/pipeline` built into a single image with `initial` and
  `recurring` build tags, deployed as two Cloud Run **Jobs**
  (`etl-initial-batch`, `etl-recurring`). The recurring job is triggered by
  Cloud Scheduler (currently at :10 and :40 past each hour).
- **Migrations** — SQL files in `migrations/` (and `db-migration/`), applied
  before deploy; see `docs/database-migrations.md`.
- **Permission sync** — `cmd/scan-permissions` scans the source for
  `RequirePermission(...)` calls and syncs the permission catalog to `ops_db`.
  In development this runs automatically at IAM module init; in production it is
  a CI/CD step.

## 1.6 Repository layout (backend)

```
cmd/
  api/                 # main API server (the modular monolith)
  pipeline/            # energy ETL (initial + recurring, build-tagged)
  pipeline-manual/     # one-off provider verification / token tools
  scan-permissions/    # source → DB permission catalog sync
internal/
  modules/             # the 8 business modules (each: domain, dto, handler, service, repository, [events])
  platform/            # registry (DI), router, server — the runtime that hosts modules
  shared/              # cross-cutting infrastructure + the `ports` contracts
migrations/, db-migration/, schema.sql   # database schema
docs/                  # documentation (this set lives under docs/architecture/)
```

Each module folder follows the same internal shape:

```
modules/<name>/
  domain/        # entities + domain rules (some modules use model/ instead)
  dto/           # request/response shapes + converters
  handler/       # Gin handlers (HTTP boundary)
  service/       # business logic, orchestration, port consumption
  repository/    # GORM persistence
  events/        # optional EventBus subscribers
  module.go      # lifecycle: Initialize, RegisterRoutes, RegisterWorkers, Port(), Set*Port()
```

Continue to [02 — Platform & Runtime](02-platform-and-runtime.md).
