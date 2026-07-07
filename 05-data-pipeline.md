# 05 — Data Pipeline (energy ingestion)

The time-series energy data that powers the dashboards, savings calculations,
and billing is **not** produced by the API. It is ingested by a separate ETL
program, `cmd/pipeline`, whose domain logic lives under
`internal/modules/energy/pipeline`. The API's energy module then reads the
resulting TimescaleDB tables read-only. There is also one *in-process* realtime
path (Tuya) that runs inside `cmd/api`.

```
cmd/pipeline/
  setup.go              # shared: config, DB connection, writer channel, runner construction
  run_initial.go        # //go:build initial   — historical backfill entry point
  run_recurring.go      # //go:build recurring — scheduled incremental entry point
  run_aggregations.go   # continuous-aggregate / rollup maintenance
internal/modules/energy/pipeline/
  config/               # pipeline configuration (accounts, credentials)
  reader/               # per-provider API clients (one package each)
  runner/               # per-provider orchestration (MeterRunner / InverterRunner)
  processor/            # raw → domain conversion
    normalizer/         # field-level cleanup/normalisation
    validator/          # value-range / sanity validation
  dqcheck/              # data-quality + device-health checks
```

## 5.1 Build-tagged entry points

The same image ships two binaries selected by build tag (`go build -tags=initial`
/ `-tags=recurring`), deployed as two Cloud Run **Jobs**:

| Build tag | Entry | Cloud Run job | Trigger |
|-----------|-------|---------------|---------|
| `initial` | `run_initial.go` | `etl-initial-batch` | Manual (`gcloud run jobs execute`) — one-time historical backfill |
| `recurring` | `run_recurring.go` | `etl-recurring` | Cloud Scheduler (≈ :10 and :40 each hour) — incremental fetch |

`run_aggregations.go` maintains TimescaleDB rollups / continuous aggregates that
the fleet endpoints depend on.

## 5.2 Orchestration shape

`run_recurring.go` is representative of the flow:

```go
setup()                  // build config, DB connection, the writer channel + writer goroutine
createMeterRunners()     // one runner per metering provider account
createInverterRunners()  // one runner per inverter provider account

sem := make(chan struct{}, 5)   // global concurrency cap: at most 5 runners at once
for each runner:  go runner.RunRecurring()   // (RunInitial() in the initial binary)
wg.Wait()
shutdown()               // drain + close the writer, close DB
```

Runners are split by data type via two interfaces in `runner/runner.go`:

- `MeterRunner` — providers that report **meter** energy stats.
- `InverterRunner` — providers that report **inverter** generation data.

Each runner: pulls from its provider's `reader`, runs the raw payload through
the `processor` (+ `normalizer`/`validator`) and `dqcheck`, and pushes the
resulting domain records onto a shared buffered channel that a single writer
goroutine drains into TimescaleDB in batches. A semaphore caps global
concurrency to 5 runners to respect provider rate limits and avoid overwhelming
the writer.

## 5.3 Provider readers

Each external solar platform gets its own `reader` package implementing a typed
reader interface (`MeterReader[T]` / inverter equivalents). Current providers:

| Reader package | Kind | Integration style |
|----------------|------|-------------------|
| `newgelex` | meter | HTTP/JSON API |
| `vsee` | meter | **HTML scraping** (`goquery`) — no public API |
| `soliscloud` | inverter | HTTP/JSON API (signed requests) |
| `deye` | inverter | HTTP/JSON API |
| `solarman` | inverter | HTTP/JSON API (token auth, `auth.go`) |
| `sungrow` | inverter | HTTP/JSON API |

A reader's job is purely **acquisition + deserialisation** into pipeline-level
structs (e.g. `reader.MeterEnergyStats`). It does not touch the database.

> `cmd/pipeline-manual/` contains small standalone verification tools per
> provider (`verify-deye`, `verify-solis`, `verify-sungrow`, `verify-vsee`,
> `verify-solarman`, `verify-gelex-emic`) plus token bootstrappers
> (`sungrow-init-token`) — used to smoke-test credentials and payloads outside
> the full pipeline.

## 5.4 Processing & data quality

`processor/processor.go` converts each provider's raw structs into the energy
domain types written to TimescaleDB:

- `ProcessRawMeterEnergyStats`, `ProcessMeterEnergyStats` → `domain.MeterEnergyStats`
- `ProcessStation` → `domain.Station`, `ProcessMeter` → `domain.Device`
- `ProcessSoliscloudEnergyStats`, `ProcessDeyeEnergyStats`,
  `ProcessSolarmanEnergyStats` → inverter domain records

Supporting stages:

- `processor/normalizer` — field-level cleanup (units, formats, null handling).
- `processor/validator` — value-range / sanity validation before persistence.
- `dqcheck` — `DataQualityCheck` (per device, optionally configured) flags
  anomalous or missing data; `healthcheck.go` feeds device-health signals.
  This is the pipeline-side counterpart to the API's device health-coefficient
  logic.

## 5.5 In-process realtime: Tuya

Separate from the batch ETL, the **energy module inside `cmd/api`** runs a
realtime consumer for Tuya smart-meter/IoT devices:

- `service.TuyaConsumer` connects to the **Tuya Pulsar** message stream
  (credentials from `cfg.Tuya`, enabled only when configured) and is started as
  a goroutine in the energy module's `RegisterWorkers`.
- Incoming device messages are persisted via `TuyaRepository` (to
  `tuya_device_data`) and broadcast to subscribers through a
  `realtime.SSEHub`.
- Clients consume the live stream at `GET /api/v1/energy/tuya/stream` using SSE
  ticket auth; history/device-list are plain REST (`/tuya/history`,
  `/tuya/devices`).

So energy data reaches TimescaleDB by two routes: **batch ETL** for the
inverter/meter providers (`cmd/pipeline`), and **realtime Pulsar** for Tuya
devices (inside the API). Both are read back by the energy module's analytics
and savings services.

See the energy module reference: [modules/energy.md](modules/energy.md).
