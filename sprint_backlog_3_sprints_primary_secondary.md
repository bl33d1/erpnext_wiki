# First 3 Sprint Backlog (Primary + Secondary Bets)
Date: 2026-02-19
Cadence: 2-week sprints
Primary bet: Automotive Workshop Chains
Secondary bet: Equipment Rental & Tool Hire

Legend:
- Size: story points (SP)
- Priority: P0/P1/P2
- Owner tags: BE (backend), FE (frontend), QA, DEVOPS, DATA

## Sprint 1 (Weeks 1-2) - Primary MVP Foundation (Automotive)

## Sprint goal
Ship pilot-ready automotive core flow: Appointment -> Repair Order -> Parts/Labor -> Invoice.

## Exit criteria
- One end-to-end repair workflow runs in staging without manual DB intervention.
- Core roles can execute day-to-day operations from workspace.
- Regression tests cover critical transitions.

| ID | Task | Priority | Size | Owner | Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AW-001 | Scaffold `automotive_workshop` app + fixtures pipeline | P0 | 3 | BE | App installs cleanly on fresh site; fixtures export/import works |
| AW-002 | Create roles + permissions matrix (`Service Advisor`, `Technician`, etc.) | P0 | 3 | BE | Unauthorized users cannot execute restricted transitions |
| AW-003 | Create `Garage Vehicle` doctype + customer linkage | P0 | 5 | BE | Vehicle profile persists and links to customer + history |
| AW-004 | Create `Service Appointment` doctype + lifecycle states | P0 | 5 | BE/FE | Schedule -> check-in -> completion path works and audited |
| AW-005 | Create `Repair Order` + `Repair Operation` child table | P0 | 8 | BE | RO transitions enforce required fields and approvals |
| AW-006 | Parts reservation service against `Item`/`Warehouse` stock | P0 | 8 | BE | Reserving parts reduces available qty and handles insufficient stock |
| AW-007 | Labor timer (start/stop) with `Labor Time Log` | P1 | 5 | BE/FE | Labor duration is accurate and linked to RO operation |
| AW-008 | Invoice generation from completed repair order | P0 | 8 | BE | `Sales Invoice` generated with parts + labor lines correctly |
| AW-009 | Automotive role-based workspace | P1 | 3 | FE | Service Advisor and Technician home screens are task-focused |
| AW-010 | Notification hooks (RO approved, ready for pickup) | P1 | 3 | BE | Email/SMS events trigger exactly once per relevant transition |
| AW-011 | Integration/transition tests for AW-003..AW-008 | P0 | 8 | QA/BE | All core happy paths + rejection paths covered in CI |
| AW-012 | Pilot staging runbook + seed data script | P1 | 5 | DEVOPS/DATA | New staging tenant can be provisioned in <60 min |

Sprint 1 total: 64 SP

## Sprint 2 (Weeks 3-4) - Primary Hardening + Multi-location Readiness

## Sprint goal
Harden automotive workflows for real pilot operations, including parts APIs and warranty processes.

## Exit criteria
- Time-to-invoice and role adoption KPIs measurable in pilot.
- Multi-location parts lookup works.
- Warranty and QC gates are enforceable.

| ID | Task | Priority | Size | Owner | Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AW-013 | VIN decode adapter in `ops_integration` | P1 | 5 | BE | VIN lookup populates vehicle metadata with fallback on failure |
| AW-014 | Parts supplier adapter (catalog + price lookup v1) | P1 | 8 | BE | Parts query returns normalized payload with retry logic |
| AW-015 | `Warranty Claim` doctype + workflow | P1 | 5 | BE | Claim path enforces evidence and approval decisions |
| AW-016 | Bay scheduling (basic constraint checks) | P1 | 5 | BE/FE | Prevents double-booking technician/bay slot |
| AW-017 | Multi-location parts visibility report | P1 | 5 | BE | Service advisor can see stock availability across sites |
| AW-018 | Service reminder automation (time/mileage rules) | P1 | 5 | BE | Reminder jobs run daily and generate communication queue |
| AW-019 | RO quality gate (`QC` state) before invoice | P0 | 3 | BE | RO cannot be invoiced unless QC checklist passed |
| AW-020 | Pilot data migration tool (customers/vehicles/history baseline) | P0 | 8 | DATA/BE | Migration completes with referential integrity checks |
| AW-021 | Observability pack (event logs + dashboard + retry queue) | P1 | 5 | BE/DEVOPS | Failed integration events visible with replay capability |
| AW-022 | Performance tuning for top 5 RO queries | P1 | 5 | BE | P95 response time < 500ms under pilot load |
| AW-023 | UAT bugfix buffer | P0 | 8 | BE/FE/QA | All blocker defects resolved before sprint close |

Sprint 2 total: 62 SP

## Sprint 3 (Weeks 5-6) - Secondary MVP (Equipment Rental)

## Sprint goal
Ship rental MVP flow: Asset availability -> Booking/Contract -> Check-out/Check-in -> Billing.

## Exit criteria
- One rental lifecycle can be completed from booking to invoice.
- Availability and status tracking is reliable for pilot asset counts.
- Billing and return inspection are auditable.

| ID | Task | Priority | Size | Owner | Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ER-001 | Scaffold `equipment_rental` app + fixtures | P0 | 3 | BE | App installs and fixture migration works |
| ER-002 | `Rental Asset Profile` + serial linkage | P0 | 5 | BE | Asset state visible (available/rented/maintenance) |
| ER-003 | `Rental Rate Card` (daily/weekly/monthly pricing) | P0 | 5 | BE | Rate lookup returns deterministic pricing for booking |
| ER-004 | `Rental Booking` + availability check service | P0 | 8 | BE | Booking fails gracefully on conflicts; no double allocation |
| ER-005 | `Rental Contract` workflow (draft/signed/active/closed) | P0 | 5 | BE | Contract state transitions are permission controlled |
| ER-006 | Check-out and check-in transaction flows | P0 | 8 | BE/FE | Asset status and location update accurately |
| ER-007 | `Rental Meter Reading` capture and validation | P1 | 5 | BE/FE | Meter readings are timestamped and contract-linked |
| ER-008 | Return inspection + damage charge workflow | P1 | 5 | BE | Damage charges can be appended before final invoice |
| ER-009 | Invoice generation from rental contract lifecycle | P0 | 8 | BE | Invoice matches rental period + adjustments |
| ER-010 | Overdue alerts + utilization dashboard | P1 | 5 | BE/FE | Overdue contracts alert and utilization KPI visible |
| ER-011 | Integration tests for full rental lifecycle | P0 | 8 | QA/BE | Full lifecycle tests pass in CI |
| ER-012 | Pilot onboarding package (seed assets + runbook) | P1 | 3 | DEVOPS/DATA | Pilot environment bootstrap in <1 hour |

Sprint 3 total: 68 SP

## Cross-sprint KPI targets (for go/no-go)

| KPI | Target by end of Sprint 3 |
| :--- | :--- |
| Automotive: technician active usage | >= 70% of pilot technicians weekly active |
| Automotive: time-to-invoice vs baseline | >= 15% faster |
| Rental: billing error rate | <= 2% |
| Rental: utilization uplift (pilot cohort) | >= 5% improvement trend |
| Critical workflow defects in production | 0 Sev-1 open |

## Kill/Pivot triggers
- Automotive pilot adoption below 50% after 4 weeks of live usage.
- Rental availability conflicts >1% of bookings after stabilization week.
- Any unresolved financial posting integrity defects at sprint end.

## Suggested team split
- Team A (Primary): AW- track (BE+FE+QA heavy).
- Team B (Secondary): ER- track starts during Sprint 2 prep and executes Sprint 3.
- Shared services: `ops_integration`, observability, and CI ownership by platform engineers.
