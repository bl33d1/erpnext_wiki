# ERPNext/Frappe Verticalization Wiki
Version: 2.1 (Refined)
Date: February 19, 2026
Audience: Architects, technical leads, autonomous coding agents

## 1. Purpose
This document is a build manual for turning ERPNext into industry-specific products without forking core.

Primary outcomes:
- Define a reusable Vertical Profile Engine.
- Classify industries by implementation readiness.
- Provide concrete profile examples and agent workflow recipes.
- Reduce risk from stale community apps and archived official repos.

Evidence tags used throughout:
- `[E]` evidence-backed from Notion or verified GitHub/docs.
- `[I]` design inference or recommendation.

## 2. How To Use This Wiki (Agentic Flow)
1. Pick an industry from Section 5.
2. Start with Section 4 (reference architecture) and apply the matching profile example from Section 6.
3. Execute Section 9 recipes in order: Discovery -> Data Model -> Workflow -> UI -> QA -> Provisioning.
4. Use Section 10 prompt templates to run coding agents repeatedly with narrow scope.
5. Track execution against Section 11 (30/60/90 roadmap).

## 3. Platform Snapshot (As Of 2026-02-19)

| Item | Current State | Evidence |
| :--- | :--- | :--- |
| ERPNext latest release | `v16.6.1` published `2026-02-19T05:04:12Z` | `[E]` GitHub releases API |
| Frappe latest release | `v16.8.0` published `2026-02-18T11:30:01Z` | `[E]` GitHub releases API |
| Core ERPNext domains in `version-15` | `distribution`, `manufacturing`, `retail`, `services` | `[E]` `erpnext/domains` |
| `frappe/hospitality` | Archived, last push `2023-02-16` | `[E]` GitHub repo API |
| `frappe/non_profit` | Archived, last push `2024-07-12` | `[E]` GitHub repo API |
| `frappe/education` | Active, last push `2026-02-18` | `[E]` GitHub repo API |
| `frappe/healthcare` repo path | Resolves to `earthians/marley` | `[E]` GitHub repo API |
| `frappe/agriculture` | Active but lower update velocity | `[E]` GitHub repo API + `[I]` interpretation |
| `revant/civil_contracting` | Community construction baseline, low recent activity | `[E]` GitHub repo API + `[I]` risk framing |
| `ucraft-com/POS-Awesome` | Popular ERPNext POS extension | `[E]` GitHub repo API |

Operational note:
- Runtime versions (Python/Node/DB) should follow your exact Bench/Frappe branch compatibility matrix, not this wiki.

## 4. Verticalization Reference Architecture

### 4.1 Design Principles
- One core ERPNext codebase per branch. `[I]`
- No direct core edits; use custom apps, hooks, custom fields, workspaces, and fixtures. `[E]` (Notion strategy) + `[I]`
- Vertical behavior should be profile-driven and tenant-aware. `[I]`
- Compliance is a separate layer from vertical workflows. `[E]` (Notion + repo signals)

### 4.2 Vertical Profile Engine (Blueprint)
A dedicated custom app (example name: `vertical_profile`) controls user-facing shape of ERPNext.

#### Data model: `Vertical Profile`

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `profile_name` | Data (unique) | Human name of profile (e.g., `construction_gc`) |
| `industry` | Select | Industry classifier for routing/reporting |
| `tier` | Select (`micro`, `growing`, `advanced`) | Feature envelope |
| `enabled_domains` | Child Table | Activate relevant domains |
| `hidden_modules` | Child Table | Suppress irrelevant modules |
| `default_workspace` | Link (`Workspace`) | Initial landing workspace |
| `feature_flags_json` | Code/JSON | Toggle optional capabilities |
| `role_mapping` | Child Table | Map generic roles to vertical-specific roles |
| `ui_rules_json` | Code/JSON | Form/view-level visibility rules |
| `workflow_pack` | Data/Link | Named workflow bundle to apply |

#### Lifecycle: profile application flow
1. Tenant/site is provisioned with `VERTICAL_PROFILE` and `TIER`. `[I]`
2. On boot/login, profile is loaded and injected into session boot payload. `[I]`
3. Navigation, workspace, and form rules are applied client-side and enforced server-side by permission gates. `[I]`
4. Feature flags control custom app behavior and menu exposure. `[I]`
5. Profile changes are versioned and auditable (fixture + migration path). `[I]`

### 4.3 Tier Model (Micro -> Growing -> Advanced)

| Tier | Target | Typical Limits | Examples |
| :--- | :--- | :--- | :--- |
| Micro | Small teams, minimal ops | Narrow module set, restricted automations | Simple POS, basic projects |
| Growing | Multi-user SMB | Expanded modules, dashboards, approvals | Multi-warehouse, richer workflows |
| Advanced | Complex ops and integrations | API-heavy, custom automation, multi-company | Deep analytics, external orchestration |

### 4.4 Multi-tenant Provisioning Model
- Shared app image, isolated site databases. `[E]` (Notion multi-tenant strategy)
- Provisioning inputs:
  - `SITE_NAME`
  - `VERTICAL_PROFILE`
  - `TIER`
  - regional/compliance app set
- Provisioning outputs:
  - installed app list
  - applied profile
  - role presets
  - workspace presets

### 4.5 Security and Permission Strategy
- Enforce role permissions server-side first; UI hiding is secondary. `[I]`
- Keep sensitive workflows separate from profile UI logic.
- For high-risk modules (finance, payroll, compliance), use explicit role allowlists.

## 5. Industry Catalog (Readiness + Build Surface)

### 5.1 Core-ready industries (high confidence)

| Industry | Core workflows | Emphasize | Hide/de-emphasize | Accelerators | Custom surface | Complexity | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Retail / Grocery | Fast POS, inventory, expiry, promotions | Stock, Selling/POS, Accounts, CRM | Projects, Manufacturing, Quality | `ucraft-com/POS-Awesome` `[E]` | Expiry + shrinkage pack, role workspaces | Medium | High |
| Professional Services | Projects, timesheets, billing, expenses | Projects, HR/Payroll, Accounts | POS, Manufacturing, heavy stock flows | Core ERPNext `[E]` | Minimal profile + reports + approvals | Low | High |
| Small Manufacturing / Job Shop | BOM, planning, job cards, WIP | Manufacturing, Stock, Quality, Buying | POS, Education, Healthcare | Core ERPNext `[E]` | Shop-floor UX simplification, scheduling add-ons | Medium-High | High |
| Education | Admissions, enrollment, fee workflows, LMS | Education, Accounts, CRM (admissions) | Manufacturing, POS | `frappe/education`, `frappe/lms` `[E]` | Role-tailored portals and integrations | Medium | High |

### 5.2 Build-next industries (medium confidence)

| Industry | Core workflows | Emphasize | Hide/de-emphasize | Accelerators | Custom surface | Complexity | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Construction | BOQ, RFIs, submittals, daily logs, pay apps | Projects, Buying, Accounts, HR | Generic retail/manufacturing menus | `revant/civil_contracting` `[E]` | Major custom construction app stack | High | Medium |
| Healthcare | Patient flow, records, billing, lab | Healthcare app domain + Accounts | Most unrelated ERP domains | `earthians/marley` `[E]` | Integration, migration, compliance hardening | High | Medium-High |
| Property / Facilities | Lease, maintenance, tenant billing | Assets, Projects, Accounts, Support | Manufacturing, POS | Community apps from ecosystem `[E]` | Strong custom data model + workflows | Medium | Medium |
| Lending / Microfinance | Loan lifecycle, repayment, delinquency | Lending + Accounts | Manufacturing, POS | `frappe/lending` `[E]` | Product/risk policies + reporting extensions | Medium-High | Medium-High |

### 5.3 Extended opportunities (lower confidence or stale ecosystem)

| Domain | Current signal | Recommendation |
| :--- | :--- | :--- |
| Agriculture | Official app exists, lower velocity | Use only with active maintenance checks |
| Hospitality | Official repo archived | Treat as fork/rebuild territory, not baseline |
| Non-profit | Official repo archived | Use community forks only after due diligence |
| Cargo/logistics | Community verticals exist | Candidate for phased build-next after technical audit |

## 6. Concrete Vertical Profile Examples

### 6.1 Construction profile example
```json
{
  "profile_name": "construction_gc",
  "industry": "construction",
  "tier": "growing",
  "enabled_domains": ["services"],
  "hidden_modules": ["Manufacturing", "POS", "Education", "Healthcare"],
  "default_workspace": "Construction Command Center",
  "feature_flags_json": {
    "rfi": true,
    "submittals": true,
    "daily_log": true,
    "progress_billing": true,
    "retainage": true
  },
  "role_mapping": [
    {"base_role": "Project User", "vertical_role": "Site Engineer"},
    {"base_role": "Accounts User", "vertical_role": "Project Accountant"}
  ]
}
```

### 6.2 Grocery/retail profile example
```json
{
  "profile_name": "grocery_smb",
  "industry": "retail_grocery",
  "tier": "micro",
  "enabled_domains": ["retail"],
  "hidden_modules": ["Manufacturing", "Projects", "Quality", "Assets"],
  "default_workspace": "Store Operations",
  "feature_flags_json": {
    "fast_pos": true,
    "expiry_tracking": true,
    "shrinkage_alerts": true,
    "multi_store": false
  },
  "role_mapping": [
    {"base_role": "Sales User", "vertical_role": "Cashier"},
    {"base_role": "Stock User", "vertical_role": "Store Keeper"}
  ]
}
```

### 6.3 Professional services profile example
```json
{
  "profile_name": "pro_services_agency",
  "industry": "professional_services",
  "tier": "growing",
  "enabled_domains": ["services"],
  "hidden_modules": ["Manufacturing", "POS", "Healthcare", "Education"],
  "default_workspace": "Delivery and Billing",
  "feature_flags_json": {
    "timesheet_required": true,
    "expense_approvals": true,
    "retainer_billing": true,
    "resource_forecasting": true
  },
  "role_mapping": [
    {"base_role": "Project User", "vertical_role": "Consultant"},
    {"base_role": "HR User", "vertical_role": "Resource Manager"}
  ]
}
```

### 6.4 Manufacturing profile example
```json
{
  "profile_name": "jobshop_manufacturing",
  "industry": "manufacturing_jobshop",
  "tier": "advanced",
  "enabled_domains": ["manufacturing"],
  "hidden_modules": ["POS", "Education", "Healthcare"],
  "default_workspace": "Shop Floor Control",
  "feature_flags_json": {
    "capacity_planning": true,
    "quality_gate": true,
    "maintenance_hooks": true,
    "real_time_job_cards": true
  },
  "role_mapping": [
    {"base_role": "Manufacturing User", "vertical_role": "Production Planner"},
    {"base_role": "Stock User", "vertical_role": "WIP Controller"}
  ]
}
```

## 7. Construction Deep Dive (Primary Custom Vertical)

### 7.1 Core custom entities
- `Construction Project` (wrapper/enhancer over ERPNext `Project`) `[E]` from Notion direction.
- `RFI`.
- `Submittal` and revision chain.
- `Daily Site Report` / `Site Diary`.
- `Schedule of Values` and `Pay Application`.
- Optional `Retention Release` transaction tool.

### 7.2 Workflow stack
1. Opportunity/quote to project conversion.
2. BOQ to task and cost-code mapping.
3. RFI cycle: Draft -> Open -> Answered -> Closed.
4. Submittal cycle with revision history and approval states.
5. Daily logs for manpower/material/equipment/events.
6. Progress billing generation and retainage handling.

### 7.3 Complexity map
- Low-medium:
  - RFI, submittals, daily logs, dashboards.
- High:
  - AIA-style cumulative billing logic.
  - Retainage GL handling.
  - Offline-first field app and sync.
  - Advanced drawing OCR/BIM integration.

### 7.4 Suggested phased delivery
- Phase 1 (MVP): RFI + Submittals + Daily Logs + project dashboards.
- Phase 2 (Finance): SOV + Pay Apps + retainage logic + print formats.
- Phase 3 (Field tech): mobile/offline + integrations + advanced analytics.

## 8. Compliance and Regionalization Layer
Model: `Core ERP + Vertical Profile + Regional Compliance App`

Verified examples:
- India: `resilient-tech/india-compliance`.
- KSA: `ERPGulf/zatca_erpgulf`.
- DACH/Swiss ecosystem options: `efeone/one_compliance`, `libracore/erpnextswiss`.

Implementation rule:
- Keep compliance app concerns separate from vertical business logic, then compose them at provisioning time.

## 9. Reusable Agent Workflow Recipes

| Agent | Goal | Inputs | Outputs | Done criteria |
| :--- | :--- | :--- | :--- | :--- |
| Discovery Agent | Identify reuse vs new build | target industry + codebase scan | reuse matrix + gap report | all major workflows classified `reuse/adapt/new` |
| Data Model Agent | Define DocTypes and relations | reuse matrix + domain entities | DocType specs + migration fixtures | schema validated and migration plan generated |
| Workflow Agent | Implement lifecycle rules | DocType specs + approvals | hooks/controllers/workflows | state transitions + notification paths tested |
| UI Workspace Agent | Build role-first UI | profile + role mapping | workspaces, list/form configs | all key roles can execute daily tasks from workspace |
| QA Agent | Regression and behavior checks | feature list + test plan | test suite and defects list | core flows pass on target branch |
| Provisioning Agent | Tenant bootstrap automation | profile + app bundle | bootstrap scripts, env templates | new tenant provisioned reproducibly |

Execution order:
1. Discovery
2. Data Model
3. Workflow
4. UI Workspace
5. QA
6. Provisioning

## 10. Prompt Templates For Coding Agents

### Template A: Vertical Profile Engine scaffold
```text
Act as a senior Frappe engineer.
Build a custom app named vertical_profile.
Tasks:
1) Create DocType Vertical Profile with fields: profile_name, industry, tier, enabled_domains, hidden_modules, default_workspace, feature_flags_json, role_mapping.
2) Add boot-time loader to inject selected profile into frappe.boot.
3) Add server-side permission gate that blocks DocTypes from hidden_modules regardless of menu visibility.
4) Provide fixtures and migration notes.
Output:
- App tree
- DocType JSON/Python
- hooks.py updates
- test cases
```

### Template B: Industry module mapper
```text
Given industry <INDUSTRY>, produce:
1) modules to emphasize,
2) modules to hide,
3) role map,
4) first three custom DocTypes,
5) complexity estimate and risk notes.
Return strict JSON and markdown table.
```

### Template C: Workflow package builder
```text
Implement workflow package <PACKAGE_NAME> for DocTypes <LIST>.
For each DocType:
- states
- transitions
- guards/validations
- notifications
- audit logging
Also generate integration tests for valid and invalid transitions.
```

### Template D: Regression harness generator
```text
Create regression tests for profile <PROFILE_NAME>.
Cover:
- permission boundaries
- hidden module enforcement
- critical transaction flows
- workflow transition correctness
Output pytest test files and a run command list.
```

## 11. 30/60/90 Roadmap

### Days 1-30 (Foundation)
- Build `vertical_profile` app.
- Implement four profile baselines:
  - construction
  - grocery/retail
  - professional services
  - manufacturing
- Stand up provisioning template for new tenants.

### Days 31-60 (Vertical execution)
- Construction MVP workflows.
- Grocery operational pack (expiry/shrinkage).
- Professional services billing/report pack.
- Manufacturing shop-floor UX pass.

### Days 61-90 (Scale and hardening)
- Compliance composition by region.
- Cross-profile regression suite.
- Multi-tenant operational hardening and observability.
- Deployment runbooks and rollback procedures.

## 12. Risk Register and Anti-patterns

| Risk | Why it matters | Mitigation |
| :--- | :--- | :--- |
| Stale accelerator dependency | Can block upgrades and security fixes | Treat stale repos as references, not hard dependencies |
| Core modification drift | Breaks upgrade path | Enforce extension-only policy and code review checks |
| UI-only hiding | Users can still access restricted DocTypes | Add strict server-side permission enforcement |
| Mixed compliance/business logic | Hard to maintain across regions | Keep compliance as composable app layer |
| Over-customization too early | Slows delivery and increases defects | Start with high-value low-complexity workflows |

## 13. Source Ledger

### Notion sources (internal)
- Frappe / ERPNext Master
- Overview Strategy
- ERPNext Manufacturing Module Deep Dive
- WORKFLOW ANALYSIS - PROJECT PHOENIX
- ENHANCEMENT PROPOSAL - PROJECT PHOENIX
- Digital Foundation (Procore -> ERPNext feasibility)

### Verified GitHub/API sources
- ERPNext latest release: https://api.github.com/repos/frappe/erpnext/releases/latest
- Frappe latest release: https://api.github.com/repos/frappe/frappe/releases/latest
- ERPNext repo: https://github.com/frappe/erpnext
- Frappe repo: https://github.com/frappe/frappe
- Hospitality status: https://github.com/frappe/hospitality
- Education: https://github.com/frappe/education
- Healthcare target: https://github.com/earthians/marley
- Agriculture: https://github.com/frappe/agriculture
- Lending: https://github.com/frappe/lending
- Civil contracting: https://github.com/revant/civil_contracting
- POS Awesome: https://github.com/ucraft-com/POS-Awesome
- India compliance: https://github.com/resilient-tech/india-compliance
- ZATCA app: https://github.com/ERPGulf/zatca_erpgulf
- DACH/Swiss references: https://github.com/efeone/one_compliance, https://github.com/libracore/erpnextswiss
- Ecosystem index: https://github.com/gavindsouza/awesome-frappe

## 14. Industry Expansion Atlas (Technical, Go-Wild Edition)

This section expands beyond the current catalog and focuses on where Frappe can become the operational system of record, not just an accounting backend.

### 14.1 Near-term expansion verticals (high buildability)

| Opportunity | Why demand is acute now | Reuse from ERPNext/Frappe | Custom app surface | Integration spine | Complexity (1-10) | 6-week MVP |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Equipment rental and tool hire | Asset-heavy SMBs need utilization + dispatch + billing | Assets, Stock, Selling, Accounts | Rental contract engine, meter billing, damage workflow | IoT meters, payment gateways | 5 | Yes |
| Property maintenance and facility ops | Distributed work orders, SLA pressure | Support, Projects, Buying, Accounts | Work order packs, building/asset hierarchies, vendor dispatch | WhatsApp/SMS, geo maps | 5 | Yes |
| Waste collection and recycling | Route complexity + compliance docs | Stock, Projects, Accounts | Route planning, pickup manifests, contamination tracking | GPS, weighbridge, municipal APIs | 7 | Partial |
| Security guard operations | Roster control, attendance fraud, SLA billing | HR, Projects, Accounts | Shift rostering, patrol checkpoints, breach workflow | Biometric devices, geofencing | 6 | Yes |
| Cleaning services networks | Multi-site recurring service contracts | Projects, HR, Accounts | Service schedule recurrence, consumables tracking, QA checklists | Mobile app, QR checkpoints | 5 | Yes |
| Cold storage warehouse operators | Temperature chain risk and claim liability | Stock, Buying, Selling, Accounts | Batch temperature ledger, SLA penalties, excursion workflows | Sensor gateways, alerts | 7 | Partial |
| Last-mile fleet and courier SMEs | High event volume and delivery proof | Stock, Selling, Accounts | Dispatch, trip ledger, POD capture, reverse logistics | Maps, mobile signatures | 7 | Partial |
| Dental clinic groups | Appointment + treatment plan + billing | Healthcare stack, Accounts | Chair-time scheduler, treatment bundle templates | Lab systems, insurance APIs | 6 | Partial |
| Veterinary clinics and hospitals | Medication, surgery, boarding mix | Stock, Accounts, Healthcare patterns | Species-aware records, care plan timelines, boarding billing | Lab vendors, payments | 6 | Partial |
| Home healthcare agencies | Visit compliance, caregiver logistics | HR, Projects, Accounts | Visit scheduling, care protocol checklists, EVV-style logs | Telehealth, geolocation | 7 | Partial |
| Specialty food processing SMBs | Traceability, recall exposure, margin squeeze | Manufacturing, Stock, Quality, Accounts | Lot genealogy, HACCP workflows, audit trace packs | Barcode/labeling, QA devices | 7 | Partial |
| Ecommerce fulfillment micro-3PL | Fast inventory movement and SLA penalties | Stock, Selling, Buying, Accounts | Client-specific SLA engine, pick/pack optimizers | Shopify/marketplaces, shipping APIs | 6 | Yes |

### 14.2 Strategic moat verticals (strong upside, deeper engineering)

| Opportunity | Why it can become a moat | Reuse from ERPNext/Frappe | Custom app surface | Integration spine | Complexity (1-10) | 6-week MVP |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Pharma distribution (regional) | Regulation + cold chain + recall complexity | Stock, Buying, Selling, Accounts, Quality | Controlled-substance workflows, batch compliance, expiry governance | e-invoice, regulatory APIs | 8 | Partial |
| Clinical diagnostics networks | High-throughput test logistics and reporting | Healthcare patterns, Stock, Accounts | Lab order orchestration, result validation pipeline, turn-around SLA | LIS machines, HL7/FHIR | 8 | No |
| Construction subcontractor operations platform | Fragmented tools, high coordination cost | Projects, Buying, Accounts, HR | Subcontract package lifecycle, payment certs, retention workflows | E-sign, drawing storage | 8 | Partial |
| Multi-brand retail franchise ops | Template rollout + performance control | Selling, Stock, Accounts, HR | Franchise governance layer, menu/catalog sync, royalty billing | POS stacks, BI | 7 | Partial |
| Agriculture input and farm advisory | Seasonal planning + inventory + financing | Buying, Stock, CRM, Accounts | Agronomy recommendations, crop cycle workflows, dealer credit | Weather, remote sensing | 8 | Partial |
| Renewable O&M contractors | Field maintenance and compliance proof | Assets, Projects, HR, Accounts | Site maintenance packs, incident response, warranty claims | SCADA/light telemetry | 8 | No |
| Maritime small-port operations | Cargo, berth slots, service charging | Projects, Stock, Accounts | Berth scheduling, vessel service events, tariff logic | AIS feeds, customs docs | 8 | No |
| Multi-tenant coworking/coliving ops | Dynamic occupancy and billing logic | Accounts, Assets, CRM | Unit inventory, occupancy pricing, amenity metering | Access control, payment providers | 6 | Yes |
| Regulated training and certification operators | Competency expiry and audit trails | Education/LMS, HR, Accounts | Competency matrix, certification recurrence, compliance reporting | Proctoring, badge providers | 7 | Partial |
| Automotive workshop chains | Parts, labor, warranty claims | Stock, Buying, Selling, Accounts | Repair order orchestration, labor clocks, warranty decision engine | VIN databases, insurer APIs | 7 | Partial |

### 14.3 Frontier bets (ahead-of-time, high-need, category-creating)

| Opportunity | Problem worth solving | Reuse from ERPNext/Frappe | New technical surface | Complexity (1-10) | Strategic value |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Carbon MRV operations ledger for SMB supply chains | SMEs will be forced into emissions reporting by buyer pressure | Accounts, Stock, Manufacturing, Projects | Emission factor graph, verifiable audit trails, supplier attestations | 9 | Very High |
| Digital product passport platform | Lifecycle traceability for cross-border commerce | Stock, Manufacturing, Quality | Product identity graph, event notarization, provenance APIs | 9 | Very High |
| AI-native procurement copilot for ERP | Buyers need autonomous RFQ, comparison, and award flows | Buying, Accounts, CRM | Agent orchestration, policy guardrails, negotiation memory | 8 | High |
| Autonomous field-workforce orchestrator | Labor shortage + schedule volatility | HR, Projects, Support | Constraint solver + agentic dispatch + real-time replanning | 9 | Very High |
| Robotics fleet operations for warehouses/factories | Mixed human/robot operations need shared control plane | Stock, Manufacturing, Assets | Robot task queueing, exception routing, digital twin events | 9 | Very High |
| Microgrid and energy community settlement | Local energy markets need settlement + compliance | Accounts, Projects, Assets | Meter event ingestion, tariff engine, settlement contracts | 10 | Very High |
| Circular economy material exchange | Secondary material markets need trust and logistics | Stock, Selling, Buying | Quality attestation marketplace, dynamic pricing, claims | 8 | High |
| Bio-manufacturing batch compliance for SMEs | Emerging regulated production needs traceability | Manufacturing, Quality, Accounts | Recipe version control, electronic batch records, QA signatures | 10 | Very High |
| Drone-first inspection ops platform | Infrastructure inspection data is operationally fragmented | Projects, Assets, Support | Geospatial evidence workflows, defect triage, revisit planner | 8 | High |
| Embedded finance for vertical ERPs | Working-capital decisions sit near transaction data | Accounts, Selling, Buying | Risk scoring, repayment orchestration, partner rails | 9 | Very High |

## 15. Unified Complexity Map (All Verticals)

### 15.1 Complexity bands and technical characteristics

| Band | Score | Typical challenge profile | Architectural patterns that matter most |
| :--- | :--- | :--- | :--- |
| Low | 1-3 | Mostly workflow/UI reshaping over existing DocTypes | Workspaces, role mapping, custom fields, light hooks |
| Medium | 4-6 | New DocTypes and moderate orchestration with limited external systems | Workflow engines, background jobs, integration connectors, fixture governance |
| High | 7-8 | Multi-entity domain logic, strict SLA/compliance, heavier integrations | Domain app boundaries, event-driven jobs, observability, migration discipline |
| Extreme | 9-10 | Safety/regulatory-grade systems, algorithmic optimization, near-real-time data | Streaming ingestion, rigorous auditability, formal policy engines, fail-safe controls |

### 15.2 What to build first at each complexity band

| Band | First deliverable | Why first |
| :--- | :--- | :--- |
| Low | Vertical Profile + role-workspace pack | Fastest path to visible value and adoption |
| Medium | 2-3 core custom DocTypes + workflow pack | Establishes vertical identity without deep infra burden |
| High | One critical end-to-end workflow with observability | Forces architecture discipline before scale |
| Extreme | Minimal compliant slice + simulation harness | De-risks correctness before commercial rollout |

## 16. Prioritized Build Waves (Expanded)

### Wave 1: Quick wins (execution speed + revenue)
- Equipment rental and tool hire.
- Property maintenance and facility operations.
- Professional services accelerator pack.
- Grocery/retail operations pack (expiry/shrinkage + POS hardening).
- Manufacturing shop-floor usability layer.

### Wave 2: Strategic moat (differentiated workflows)
- Construction subcontractor platform.
- Waste and recycling operations.
- Pharma distribution with compliance layer.
- Renewable O&M operations.
- Franchise operations control plane.

### Wave 3: Frontier bets (optionality and category creation)
- Carbon MRV operational ledger.
- Digital product passport workflows.
- AI-native procurement and workforce orchestration.
- Microgrid settlement stack.
- Robotics fleet coordination layer.

### Wave 0 prerequisite (do this once, before all waves)
- Harden `vertical_profile` as platform primitive.
- Build shared integration toolkit (auth, retries, monitoring, mapping).
- Build a reusable test harness for profile-level regression.

## 17. Top 5 ROI Shortlist (Deep Gemini Pass, Exact Opportunity List)

Scope note:
- Excluded by request: construction, grocery/retail, professional services, small manufacturing/job shop, education, healthcare, property/facilities.
- This ranking comes from a multi-pass Gemini workflow using the exact expansion list in Section 14.
- `gemini-3-pro-preview` was capacity-constrained at runtime; heavy passes were executed on `gemini-2.5-pro`.

### 17.1 Weighted scoring model
- Pain intensity: 20%
- Time-to-value: 20%
- ERPNext/Frappe reuse: 15%
- Integration risk inverse: 15%
- Competitive whitespace: 10%
- Expansion/upsell: 10%
- Compliance/lock-in moat: 10%

### 17.2 Top 10 ranked opportunities

| Rank | Vertical | Weighted score (0-10) |
| :--- | :--- | :--- |
| 1 | Specialty Food Processing SMBs | 8.10 |
| 2 | Equipment Rental and Tool Hire | 7.90 |
| 3 | Cold Storage Warehouse Operators | 7.80 |
| 4 | Automotive Workshop Chains | 7.70 |
| 5 | Renewable O&M Contractors | 7.65 |
| 6 | Ecommerce Fulfillment Micro-3PL | 7.55 |
| 7 | Waste Collection and Recycling | 7.20 |
| 8 | Security Guard Operations | 7.10 |
| 9 | Agriculture Input and Farm Advisory | 6.85 |
| 10 | Last-mile Fleet and Courier SMEs | 6.75 |

### 17.3 Final top 5 (ROI list)

| Rank | Vertical | Why now (technical-commercial) | 6-week MVP boundary | 90-day build extension | Main technical risk | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Specialty Food Processing SMBs | FSMA-style traceability pressure + strong batch/quality fit with ERP primitives | BOM/recipe + batch/lot tracking + QC template + batch stock reporting | forward/backward traceability, expiry/FEFO, scale integration, yield dashboards | multi-level batch/by-product modeling complexity | High |
| 2 | Equipment Rental and Tool Hire | Strong utilization/billing pain, fast path to measurable ROI | rental asset status, booking calendar, rental contract workflow, utilization dashboard | recurring invoicing, usage-based rates, maintenance automation, customer portal | real-time availability and pricing logic correctness | High |
| 3 | Cold Storage Warehouse Operators | High-value cold chain risk + compliance logging demand | warehouse zones + 3PL segregation + temperature log doctype + baseline WMS flow | IoT ingestion + alerting + pallet/LPN tracking + FEFO and customer SLA reporting | high-frequency sensor ingestion + event processing architecture | Medium-High |
| 4 | Automotive Workshop Chains | High transaction volume and repeat service workflows with clear workflow digitalization | vehicle/service history, appointment calendar, repair order + parts/labor linkage, invoice flow | VIN decode, chain-wide parts visibility, reminders, supplier API integration | parts API/catalog reliability and ongoing data maintenance | High |
| 5 | Renewable O&M Contractors | Rapid distributed asset base growth needs preventive + corrective orchestration | asset register + PM schedule + reactive work orders + visit tracking | offline technician workflows, SLA uptime reporting, SCADA-triggered tickets | offline sync and field reliability in low-connectivity environments | Medium-High |

### 17.4 Stress-test rerank (execution reality check)

| Scenario | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Fastest cashflow (90 days) | Automotive Workshops | Equipment Rental | Specialty Food Processing | Renewable O&M | Cold Storage |
| Strongest moat (2-3 years) | Cold Storage | Specialty Food Processing | Renewable O&M | Automotive Workshops | Equipment Rental |
| Lowest implementation failure risk | Automotive Workshops | Equipment Rental | Renewable O&M | Specialty Food Processing | Cold Storage |

### 17.5 Board-style recommendation (from adversarial pass)
- Primary bet: Automotive Workshop Chains
- Secondary bet: Equipment Rental and Tool Hire
- Opportunistic bets: Renewable O&M, Specialty Food Processing
- Drop for now: Cold Storage (high implementation and operational risk early)

### 17.6 Kill criteria summary (use before scaling)

| Vertical | Early kill signal |
| :--- | :--- |
| Specialty Food Processing | onboarding >60 days and inability to pass pilot traceability audit |
| Equipment Rental | <5% utilization lift in 90 days and >2% billing error rate |
| Cold Storage | cannot run full inbound-putaway-pick-outbound cycle with near-perfect accuracy in pilot |
| Automotive Workshops | time-to-invoice worsens after deployment and technician adoption stays low |
| Renewable O&M | field crews reject mobile/offline workflow and dispatch optimization shows no measurable gain |

### 17.7 External evidence anchors used
- FDA FSMA food traceability rule: https://www.fda.gov/food/food-safety-modernization-act-fsma/fsma-final-rule-food-traceability
- U.S. Census e-commerce indicator: https://www.census.gov/retail/ecommerce.html
- BLS automotive service technicians outlook: https://www.bls.gov/ooh/installation-maintenance-and-repair/automotive-service-technicians-and-mechanics.htm
- BLS security guards outlook: https://www.bls.gov/ooh/protective-service/security-guards.htm
- Renewable O&M market commentary (Wood Mackenzie): https://www.woodmac.com/news/opinion/global-wind-and-solar-om-markets-to-double-by-2031/
- Equipment rental market sources (industry/investor trend anchors): https://www.fortunebusinessinsights.com/equipment-rental-market-102736, https://investors.unitedrentals.com, https://ashtead-group.com/investors/results-centre
- EU Ecodesign/ESPR context for digital product passport class: https://ec.europa.eu/growth/industry/sustainability/ecodesign-sustainable-products-regulation_en
