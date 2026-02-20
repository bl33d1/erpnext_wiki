# External Context Pack: ERPNext/Frappe (Web + GitHub)

## Live Version Snapshot (GitHub API)
- ERPNext latest release:
  - tag: `v16.6.1`
  - published_at: `2026-02-19T05:04:12Z`
  - url: https://github.com/frappe/erpnext/releases/tag/v16.6.1
- Frappe latest release:
  - tag: `v16.8.0`
  - published_at: `2026-02-18T11:30:01Z`
  - url: https://github.com/frappe/frappe/releases/tag/v16.8.0

## Official Repos
- ERPNext: https://github.com/frappe/erpnext
- Frappe Framework: https://github.com/frappe/frappe

## ERPNext Core Scope Signals (from repo README and modules list)
### Core business areas listed by ERPNext README
- Accounting
- Warehouse Management
- CRM
- Sales
- Purchase
- HRMS
- Project Management
- Support
- Asset Management
- Quality Management
- Manufacturing
- Website Management

### `erpnext/modules.txt` (version-15 branch)
- Accounts
- CRM
- Buying
- Projects
- Selling
- Setup
- Manufacturing
- Stock
- Support
- Utilities
- Assets
- Portal
- Maintenance
- Regional
- ERPNext Integrations
- Quality Management
- Communication
- Telephony
- Bulk Transaction
- Subcontracting
- EDI

## ERPNext Built-in Domain Profiles (from `erpnext/domains/*.py` on version-15)
- Distribution
- Manufacturing
- Retail
- Services

### Domain Desktop Icon Sets (evidence of default vertical UX shaping)
- Distribution icons include: Item, Customer, Supplier, Sales Order, Purchase Order, Sales Invoice, CRM.
- Manufacturing icons include: Item, BOM, Work Order, Sales Order, Purchase Order, Accounts, HR.
- Retail icons include: POS, Item, Customer, Sales Invoice, Purchase Order, Accounts.
- Services icons include: Project, Timesheet, Customer, Sales Order, Sales Invoice, CRM, Expense Claim, Employee.

## Frappe Ecosystem Signals for Vertical Expansion
### Official Frappe apps (high-level)
- HRMS: https://github.com/frappe/hrms
- CRM: https://github.com/frappe/crm
- Helpdesk: https://github.com/frappe/helpdesk
- LMS / Learning: https://github.com/frappe/lms
- Education: https://github.com/frappe/education
- Wiki: https://github.com/frappe/wiki
- Insights (BI): https://github.com/frappe/insights
- Mobile: https://github.com/frappe/mobile

### Curated ecosystem index (Awesome Frappe)
Source: https://github.com/gavindsouza/awesome-frappe

Notable vertical and regional examples listed there include:
- Agriculture (`frappe/agriculture`)
- Healthcare (`frappe/healthcare`)
- Hospitality (`frappe/hospitality`)
- Lending (`frappe/lending`)
- Non Profit (`frappe/non_profit`)
- Cargo Management (`AgileShift/cargo_management`)
- Restaurant variants (`ury-erp/ury`, `quantumbitcore/erpnext-restaurant`)
- Property Management (`aakvatech/PropMS`)
- Service Management (`aakvatech/servicems`)
- Country/regional packs (India compliance, ERPNext Germany/France/Thailand/etc.)

## Additional Ecosystem Signals (GitHub search)
- Strong POS specialization activity:
  - `bailabs/tailpos` (offline-first POS)
  - `ucraft-com/POS-Awesome`
- Compliance and localization growth:
  - `yarsa/nepal-compliance`
  - `libracore/erpnextswiss`
- Industry-specific examples:
  - `AgileShift/cargo_management` (freight forwarding)
  - `ury-erp/ury` (restaurant operations)

## Implication for Wiki Design
- ERPNext can be positioned as:
  1. Core horizontal ERP backbone (finance, stock, purchasing, selling, projects).
  2. Verticalization platform via domains, app extensions, and profile-driven UX.
  3. Regionalization platform via compliance packs.
- A practical industry wiki should therefore classify by:
  - vertical (industry workflow)
  - module fit (use/hide/disable)
  - extension pattern (custom fields/hooks/doctype/custom app)
  - complexity tier (configuration vs engineering-heavy)
  - available ecosystem accelerators (official/community apps)
