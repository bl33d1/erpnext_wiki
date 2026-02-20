# Notion Context Pack: ERPNext/Frappe (for Wiki Generation)

## Source Pages
- Frappe / ERPNext Master: https://www.notion.so/28590bd888bc80db94aed6ba6ee6cfb7
- Overview Strategy: https://www.notion.so/28590bd888bc807daa46c3d4c0969f41
- ERPNext Manufacturing Module Deep Dive: https://www.notion.so/28590bd888bc8015979cd9a5b1d0e9d8
- WORKFLOW ANALYSIS - PROJECT PHOENIX: https://www.notion.so/2b090bd888bc8026a2ffedce9bb842d0
- ENHANCEMENT PROPOSAL - PROJECT PHOENIX: https://www.notion.so/2b090bd888bc80d4b7e0c4fe4d874c45
- The Digital Foundation (Procore -> ERPNext): https://www.notion.so/2b990bd888bc805c8f49e40476c7c3ca
- LLM FEED MASTERPROMPTS: https://www.notion.so/2b990bd888bc80339098c20a71e45956

## High-Level Program Intent
- Transform ERPNext from a broad horizontal ERP into modular, vertical-specific SaaS offerings.
- Use a single codebase with profile-driven configuration instead of deep forks.
- Keep "extend, don't modify" as a hard technical rule for ERPNext compatibility.

## Core Architecture Patterns (Repeated Across Notes)
- Vertical Profile DocType controls:
  - enabled domains
  - hidden modules
  - workspace config
  - field visibility rules
  - workflow config
  - POS config
- Configuration hierarchy:
  - ERPNext Core -> Vertical Profile -> Tenant Config -> Role Permissions -> User Preferences
- Multi-tenant strategy:
  - shared app image, separate tenant DB/site
  - environment variables like `VERTICAL_PROFILE` and `TIER`
- Feature-tiering:
  - micro/starter -> growing -> advanced/professional
  - progressive feature unlock and usage-based upgrade suggestions

## Industry Verticals Explicitly Mentioned in Notion
### Construction
- Key workflows:
  - tendering/quoting + BOQ
  - project setup from accepted quote
  - material/procurement and site warehouses
  - subcontractor lifecycle
  - daily site reporting
  - budget burn and real-time profitability
- Proposed custom modules:
  - Daily Site Report / Site Diary
  - RFI module with workflow states
  - Submittals + revisions
  - Progress Billing (AIA G702/G703 style)
  - Retainage accounting logic
- Known complexity zones:
  - offline-first mobile capture
  - OCR drawing extraction/auto-linking
  - BIM viewer integration

### Grocery / Supermarket / Minimarket
- Key workflows:
  - ultra-fast POS checkout
  - expiry tracking and markdowns
  - shrinkage/theft/spoilage control
  - stock transfer and replenishment
- Proposed features:
  - minimal POS view with quick keys
  - daily expiry scans and auto-discount
  - anomaly detection for voids
  - demand/reorder automation

### Retail (Fashion/Electronics/Cosmetics)
- Key workflows:
  - omnichannel stock consistency
  - variant complexity (size/color/style)
  - promotions and returns
  - loyalty programs
- ERPNext emphasis:
  - POS + Inventory + CRM + Ecommerce

### Clinics / Outpatient
- Key workflows:
  - appointments, queue management
  - patient records and prescriptions
  - lab/basic billing + insurance touchpoints
- Emphasis:
  - simplified healthcare experience (not full enterprise hospital complexity)

### Service Companies (HVAC/Plumbing/Electrical)
- Key workflows:
  - ticket intake
  - technician dispatch/routing
  - van parts inventory
  - completion evidence + invoicing
  - contracts/renewals

### Professional Services
- Key workflows:
  - project/retainer management
  - timesheets and billable utilization
  - resource planning
  - client reporting

### Small Manufacturing / Job Shops
- Key workflows:
  - quote-to-order
  - scheduling and WIP tracking
  - material planning
  - quality checkpoints
  - job costing and delivery date confidence

## ERPNext Manufacturing Deep-Dive Notes (Technical)
- Core DocTypes highlighted:
  - BOM, Work Order, Job Card, Production Plan, Operation, Workstation, Manufacturing Settings
- Common extension points:
  - custom fields on Work Order/BOM/Operation
  - hooks on Job Card/Production Plan/Stock Entry
  - new DocTypes for downtime, machine maintenance, shift management, quality add-ons
- Integration surface:
  - stock entries for manufacturing and transfer
  - accounting GL flow from stock movements
  - whitelisted methods in manufacturing module for automation

## Enhancement Proposal Signals (Cross-Vertical SaaS)
- Vertical profile and feature tiers are priority #1.
- Tenant provisioning automation in ~60 seconds is a target state.
- Analytics must be vertical-aware, not generic.
- Mobile UX must be role+vertical specific.
- Integration marketplace should expose vertical-relevant connectors.
- Compliance packs differ by vertical (construction/healthcare/manufacturing examples).

## Procore-vs-ERPNext Feasibility Notes
- Easy/low-medium custom app opportunities:
  - RFIs
  - site diaries/daily logs
  - submittals with workflows
  - construction budget dashboards over existing data
- High-complexity areas:
  - retainage-native GL handling
  - AIA billing cumulative logic
  - robust offline field app
  - drawing OCR and smart links
  - advanced scheduling/Gantt parity

## Agentic Build Strategy Seeds from LLM Masterprompts
- Sequence used in notes:
  1) Core project hierarchy and CSI structures
  2) RFI engine
  3) Submittals
  4) Daily Log
  5) Schedule of Values
  6) Payment Application
  7) Retainage GL logic
  8) G702/G703 print format
  9) PM dashboard analytics
- Emphasis:
  - convert each capability into executable build prompts with clear DocTypes, workflows, and hooks

## Required Output Orientation for Final Wiki
- Purpose: reusable knowledge base for creating many ERPNext/Frappe industry variants and later agentic workflow automation.
- Must include:
  - exhaustive industry candidate list
  - module mapping by industry (use/hide/disable)
  - data model and extension blueprint per industry
  - low-hanging fruit vs high-complexity roadmap
  - implementation patterns aligned with Frappe best practices
