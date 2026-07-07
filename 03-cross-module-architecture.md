# 03 — Cross-Module Architecture

Modules must not import each other's packages. All inter-module communication
goes through one of two mechanisms, both defined in `internal/shared`:

1. **Ports** — synchronous, request/response, in-process interface calls.
   Defined in `internal/shared/ports`. Used when a module needs an answer *now*
   (e.g. "does this customer own this station?").
2. **EventBus** — asynchronous, fire-and-forget pub/sub. Defined in
   `internal/shared/events`. Used to react to something that happened (e.g.
   "a user was deactivated").

Ports give you a compile-time-checked dependency graph; events give you loose
coupling for side effects. Both are deliberately small.

---

## 3.1 The Ports pattern

`internal/shared/ports` holds interfaces and the minimal DTO structs they pass.
A module that *owns* a capability **implements** the interface (usually on its
service); a module that *needs* it **depends on the interface** and receives a
concrete implementation via a `Set*Port()` call at startup.

Three modules expose a **composite port** — a struct bundling the interfaces
they provide — returned from `Module.Port()`:

```go
// internal/shared/ports/module_ports.go
type EnergyPort struct {
    StationLookup    StationLookup
    DeviceDataLookup DeviceDataLookup
}
type CustomerPort struct {
    CustomerLookup        CustomerLookup
    StationOwnership      StationOwnership
    CustomerStationMapper CustomerStationMapper
}
type IAMPort struct {
    UserLookup UserLookup
}
```

The notifications, activity, and event-log ports are *not* composite — they are
single interfaces published into `registry.Dependencies` during `Initialize`
(see [02 §2.2](02-platform-and-runtime.md#22-dependencies-container-the-di-root)).

### Port catalog

| Port interface | File | Implemented by | Consumed by | Purpose |
|----------------|------|----------------|-------------|---------|
| `UserLookup` | `user.go` | iam (`UserService`) | customer, activity | Resolve user IDs → names/roles; validate assignees |
| `CustomerLookup` | `customer.go` | customer (`CustomerService`) | iam, energy | Customer existence, basic info, email, EVN price |
| `CustomerStationMapper` | `customer.go` | customer (`InstallationAppendixService`) | energy | One row per (customer, installation, station) for fleet analytics |
| `StationOwnership` | `station_ownership.go` | customer (`InstallationAppendixService`) | energy | "Does customer X own station/device Y?" — portal data scoping |
| `StationLookup` | `station.go` | energy (`StationService`) | billing, customer | Station info + device health by ID |
| `DeviceDataLookup` | `device_data.go` | energy (`StationService`) | customer | Device/telemetry lookups for the portal "my devices" view |
| `NotificationPort` | `notification.go` | notifications (`NotificationService`) | customer, activity, billing | `Send(...)` an in-app notification |
| `ActivityPort` | `activity.go` | activity (`ActivityService`) | customer | `Log/List/MyTasks/Update`; register a `LeadActivityHook` |
| `EventLogPort` | `event_log.go` | customer (adapter over `EventLogRepository`) | activity | Append to the shared `event_log` table |
| `ActivityEntityLookup` | `entity_ref.go` | customer (adapter over lead/deal services) | activity | Resolve lead/deal IDs → name+stage for inbox enrichment |
| `LeadActivityHook` | `activity.go` | customer (`LeadService`) | activity | Trigger lead status side-effects when an activity is logged |

The DTO structs in these files (e.g. `CustomerInfo`, `StationInfo`,
`DeviceHealthInfo`, `CustomerStationRow`, `EntityRef`) are intentionally narrow
projections so neither side leaks its domain types across the boundary.

### Adapters

When the natural implementer is a repository rather than a service, the owning
module wraps it in a small adapter inside its `module.go`. Examples in the
customer module:

- `eventLogAdapter` — implements `EventLogPort` over `EventLogRepository`.
- `activityEntityLookupAdapter` — implements `ActivityEntityLookup` over the
  lead and deal services (`LookupRefs`).
- `driveLinkLocator` — resolves a Google Drive folder URL from the lead/deal/
  appendix that owns an uploaded object, so the stored-object handler can mirror
  files to Drive without importing lead/deal logic.

### Deprecated direct accessors

Several modules still expose older `UserService()`, `InvoiceService()`,
`StationLookup()`, `SetStationLookup(...)` style methods, all marked
**Deprecated** in favour of `Port()` / `Set*Port()`. New cross-module wiring
should use the composite-port methods only.

---

## 3.2 The EventBus

`internal/shared/events/event.go` is an in-process pub/sub bus:

```go
type DomainEvent struct { ID uuid.UUID; Type string; Timestamp time.Time; Payload any }
type EventHandler func(ctx context.Context, event DomainEvent) error

bus.Subscribe(eventType, handler)   // many handlers per type
bus.Publish(ctx, event)             // handlers run synchronously, in order
```

Important semantics:

- **Synchronous execution.** Despite being called the async mechanism,
  `Publish` runs each subscriber inline. A subscriber error is currently
  *swallowed* (the loop `continue`s) — there is a `TODO` for logging, retry, and
  a dead-letter queue. Treat handlers as best-effort side effects, not as
  transactional steps.
- **In-process only.** It exists to decouple modules within the monolith, not
  for durability. If durability matters, the source module writes to
  `event_log` (via `EventLogPort`) in addition to publishing.

### Event catalog (`internal/shared/events/types.go`)

| Constant | String | Published by | Subscribed by |
|----------|--------|--------------|---------------|
| `UserStatusChangedEvent` | `user.status.changed` | iam (user service) | billing (`HandleUserStatusChanged` → updates bank-account statuses) |
| `AuditCreatedEvent` | `audit.created` | iam services | iam (`HandleAuditCreated` → batched audit write) |
| `InvoiceReminderRequestedEvent` | `invoice.reminder.requested` | billing | billing (email reminder) |
| `DealStatusChangedEvent` | `deal.status_changed` | customer (deal service) | — / notifications side effects |
| `LeadStatusChangedEvent` | `lead.status_changed` | customer (lead service) | — |
| `PaymentReceivedEvent` | `payment.received` | billing | — |

> Note: most user-facing "X happened, tell someone" flows now go through the
> **NotificationPort** (synchronous, persisted, delivered over SSE) rather than
> the EventBus. The EventBus is mainly used for the audit-log fan-out and the
> billing reaction to user status changes. See the notification type catalog in
> [modules/notifications.md](modules/notifications.md).

---

## 3.3 The dependency graph

Combining the port wiring from `main.go` with the event subscriptions:

```
                         ┌─────────────────────────────────────────────┐
                         │                    iam                      │
                         │  provides: UserLookup                        │
                         │  publishes event: user.status.changed        │
                         └───────────────┬──────────────┬──────────────┘
              UserLookup                 │              │ user.status.changed (EventBus)
        ┌────────────────────────────────┘              └──────────────┐
        ▼                                                               ▼
  ┌───────────┐  CustomerLookup (iam needs it) ┌──────────────┐   ┌──────────┐
  │  customer │◄──────────────────────────────►│   energy     │   │ billing  │
  │           │  StationOwnership ─────────────►│              │   │          │
  │  provides:│  CustomerStationMapper ────────►│  provides:   │   │ consumes:│
  │  Customer │                                 │  StationLookup├──►│ Station  │
  │  Lookup,  │◄── StationLookup, DeviceData ───┤  DeviceData  │   │ Lookup   │
  │  Station  │                                 │  Lookup      │   └──────────┘
  │  Ownership│                                 └──────────────┘
  │  EventLog │
  │  Activity │
  │  EntityLk │
  └─────┬─────┘
        │ NotificationPort, ActivityPort (consumed by customer)
        │ EventLogPort, ActivityEntityLookup, LeadActivityHook (customer ↔ activity)
        ▼
  ┌───────────┐                      ┌──────────────┐
  │ activity  │  NotificationPort ──►│ notifications │
  │ consumes: │                      │ provides:     │
  │ UserLookup│                      │ NotificationPort
  │ EventLog  │                      └──────────────┘
  │ EntityLk  │
  └───────────┘

  cache, analytics: standalone (no cross-module ports; admin-only)
```

Reading guide:

- **iam** is depended on by everyone (auth), but only *calls* customer
  (`CustomerLookup`, to validate customer links on users).
- **customer** is the busiest hub: it consumes energy, iam, notifications, and
  activity, and provides customer/ownership/event-log/entity-lookup ports.
- **energy** consumes customer (ownership + fleet map) and provides station
  data to customer and billing.
- **billing** only consumes energy's `StationLookup` and subscribes to one IAM
  event.
- **activity** and **notifications** are leaf-ish: activity orchestrates
  user/event-log/entity lookups and pushes notifications; notifications is a
  pure provider.
- **cache** and **analytics** have no business-module dependencies.

Continue to [04 — Shared Infrastructure](04-shared-infrastructure.md).
