# App Boundary Design: Primary + Secondary Bets
Date: 2026-02-19
Scope: Primary bet (`automotive_workshop`) + Secondary bet (`equipment_rental`)

## 1. Design Goals
- Keep ERPNext core upgradeable (no core forks).
- Isolate domain logic in dedicated custom apps.
- Reuse ERPNext primitives aggressively for speed.
- Keep integration risk localized behind adapters.

## 2. Target App Topology

| Layer | App | Responsibility |
| :--- | :--- | :--- |
| Platform | `vertical_profile` | Profile selection, workspace shaping, role mapping, feature flags |
| Domain (Primary) | `automotive_workshop` | Service workflows, repair lifecycle, parts/labor orchestration |
| Domain (Secondary) | `equipment_rental` | Rental lifecycle, availability, check-out/check-in, rental billing |
| Shared Integration | `ops_integration` | External API adapters (VIN, parts suppliers, SMS/email, telematics/meter feeds) |
| ERP Core | `frappe`, `erpnext` | Accounts, Stock, Buying, Selling, CRM, base auth/perms |

Boundary rule:
- `automotive_workshop` and `equipment_rental` own their domain DocTypes.
- ERPNext DocTypes (`Sales Invoice`, `Item`, `Stock Entry`, `Customer`, etc.) are treated as platform primitives, accessed through service functions, not ad-hoc writes spread everywhere.

## 3. Bounded Contexts

## 3.1 Automotive Workshop Context

### Core workflows
- Appointment -> estimate -> repair order -> labor/parts consumption -> invoice -> history/reminders.

### Domain-owned DocTypes (custom)
- `Garage Vehicle` (use wrapper even if native vehicle exists; map if needed)
- `Service Appointment`
- `Repair Order`
- `Repair Operation` (child)
- `Labor Time Log`
- `Parts Reservation`
- `Service Inspection Checklist`
- `Warranty Claim`
- `Service Recommendation`

### ERPNext primitives reused
- `Customer`
- `Item` (parts, labor services)
- `Warehouse`
- `Stock Entry` / `Delivery Note` patterns for parts movement
- `Sales Invoice`
- `Payment Entry`

### State models
- `Service Appointment`: `Scheduled -> Checked In -> In Service -> Completed -> No Show/Cancelled`
- `Repair Order`: `Draft -> Diagnosed -> Approved -> In Progress -> QC -> Ready to Invoice -> Closed`
- `Warranty Claim`: `Draft -> Submitted -> Approved/Rejected -> Settled`

### Domain service contracts (internal)
- `create_repair_order_from_appointment(appointment_id)`
- `reserve_parts(repair_order_id)`
- `start_labor_timer(repair_order_id, operation_id, technician_id)`
- `close_labor_timer(log_id)`
- `generate_invoice(repair_order_id)`

### External adapters (through `ops_integration`)
- VIN decode provider adapter.
- Parts catalog/pricing adapter.
- SMS/email notification adapter.

## 3.2 Equipment Rental Context

### Core workflows
- Asset onboarding -> availability -> booking/contract -> check-out -> meter/usage capture -> return inspection -> invoicing/charges.

### Domain-owned DocTypes (custom)
- `Rental Asset Profile`
- `Rental Rate Card`
- `Rental Booking`
- `Rental Contract`
- `Rental Dispatch`
- `Rental Return Inspection`
- `Rental Meter Reading`
- `Rental Damage Charge`

### ERPNext primitives reused
- `Item` + serial tracking
- `Customer`
- `Warehouse`
- `Sales Order`/`Sales Invoice`
- `Payment Entry`
- `Asset` (optional linkage for maintenance lifecycle)

### State models
- `Rental Booking`: `Requested -> Confirmed -> Dispatched -> Active -> Returned -> Closed`
- `Rental Contract`: `Draft -> Signed -> Active -> Completed -> Cancelled`
- `Rental Return Inspection`: `Pending -> Completed -> Damage Assessed -> Settled`

### Domain service contracts (internal)
- `check_availability(asset_ids, start, end)`
- `create_contract_from_booking(booking_id)`
- `checkout_assets(contract_id)`
- `capture_meter(contract_id, asset_id, reading)`
- `checkin_assets(contract_id)`
- `generate_rental_invoice(contract_id)`

### External adapters (through `ops_integration`)
- E-sign adapter.
- Payment link adapter.
- Telematics/hour-meter ingestion adapter (phase 2+).

## 4. Shared Integration Boundary (`ops_integration`)

### Why separate
- Prevent vendor-specific code from leaking into domain apps.
- Enable swap/retry/circuit-breaker behavior centrally.

### Minimum shared DocTypes
- `Integration Endpoint`
- `Integration Credential` (encrypted)
- `Integration Event Log`
- `Integration Retry Queue`

### Adapter interface pattern
- `adapter_name.validate_config()`
- `adapter_name.fetch(reference)`
- `adapter_name.push(payload)`
- Standard response envelope: `{ok, data, error_code, raw_ref}`

### Reliability requirements
- Idempotency key for all inbound events.
- Retries with exponential backoff.
- Dead-letter queue after N retries.

## 5. Permission and Security Boundary

### Roles (minimum)
- Automotive:
  - `Service Advisor`
  - `Workshop Manager`
  - `Technician`
  - `Parts Manager`
  - `Warranty Officer`
- Rental:
  - `Rental Dispatcher`
  - `Rental Yard Manager`
  - `Rental Billing`
  - `Rental Technician`

### Rules
- Domain apps enforce server-side permission checks even if UI hides menus.
- Financial posting rights remain restricted to accounting roles.
- High-risk state transitions require role-bound approvals.

## 6. Data Ownership Rules
- Domain app owns schema and lifecycle for its custom DocTypes.
- ERPNext transactional DocTypes are treated as downstream posting targets.
- Cross-context writes only through service functions, never direct random DB updates.

## 7. Event and Observability Design

### Domain events (recommended)
- Automotive:
  - `repair_order.created`
  - `repair_order.approved`
  - `repair_order.ready_for_invoice`
  - `repair_order.closed`
- Rental:
  - `rental_booking.confirmed`
  - `rental_contract.activated`
  - `rental_assets.checked_out`
  - `rental_assets.checked_in`
  - `rental_contract.invoiced`

### Observability baseline
- Structured logs per event with trace id.
- Queue latency and retry metrics.
- Top 10 slowest domain operations dashboard.

## 8. Migration and Rollout Strategy

### Phase strategy
1. Build domain MVP for one pilot tenant each.
2. Prove business KPI uplift.
3. Harden and templatize profile for multi-tenant rollout.

### Migration constraints
- Automotive: preserve service history integrity.
- Rental: preserve asset availability and contract continuity.

## 9. Non-negotiable Guardrails
- No direct edits to ERPNext core files.
- All custom fields/workflows exported as fixtures.
- Every workflow transition has tests for valid and invalid paths.
- Every external integration has graceful degradation path.
