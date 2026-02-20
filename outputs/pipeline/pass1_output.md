Here is the strategic blueprint for ERPNext/Frappe Industry Verticalization, derived strictly from the provided context.

# ERPNext Verticalization Strategy: Wiki Blueprint

## 1. Executive Framing
*   **Single Codebase, Multiple Profiles:** The core architectural mandate is to maintain a single ERPNext codebase driven by a "Vertical Profile" configuration rather than maintaining deep forks.
*   **"Extend, Don't Modify":** Strict technical adherence to Frappe’s extensibility model (hooks, custom apps) ensures upstream compatibility with ERPNext core updates.
*   **Configuration Hierarchy:** System logic flows from ERPNext Core $\to$ Vertical Profile $\to$ Tenant Config $\to$ Role Permissions $\to$ User Preferences.
*   **Multi-Tenancy:** Strategy relies on a shared app image with separate tenant databases/sites, controlled via environment variables like `VERTICAL_PROFILE` and `TIER`.
*   **Feature Tiering:** Vertical profiles are further segmented by complexity (Micro/Starter $\to$ Growing $\to$ Advanced) to unlock features progressively.
*   **Vertical-Specific UX:** Success depends on hiding irrelevant modules and presenting a UI tailored to specific roles (e.g., Construction Site Manager vs. Retail Cashier).

## 2. Industry Taxonomy
Based on the provided context, the following industries are explicitly targeted for verticalization:
1.  **Construction** (Project Phoenix/Procore alternative)
2.  **Grocery / Supermarket / Minimarket**
3.  **Retail** (Fashion/Electronics/Cosmetics)
4.  **Clinics / Outpatient Healthcare**
5.  **Service Companies** (HVAC/Plumbing/Electrical)
6.  **Professional Services**
7.  **Small Manufacturing / Job Shops**

## 3. Industry-by-Industry Profile Table

| Industry | Core Workflows | Modules to Emphasize | Modules to Hide/De-emphasize | Key Custom DocTypes (Proposed) | Key Workflows & Automations | Est. Complexity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Construction** | Tendering/Quoting, Subcontractor mgmt, Site reporting, Progress billing | Projects, Buying, Accounting, HR | Manufacturing, Quality, CRM (Retail focus) | Daily Site Report (Diary), RFI, Submittals, AIA Pay App (G702/703) | Auto-link RFI to Drawings, Retainage Accounting logic, Budget Burn alerts | **High** |
| **Grocery / Supermarket** | High-speed checkout, Expiry tracking, Shrinkage control | POS, Stock, Buying | Projects, Manufacturing, Support | Expiry Log, Shrinkage Report | Daily expiry scans $\to$ Auto-discount, Anomaly detection for POS voids | **Medium** |
| **Retail** | Omnichannel sales, Variant mgmt, Loyalty, Returns | POS, Inventory, CRM, E-commerce | Projects, Manufacturing | Loyalty Program Rules, Returns Authorization | Stock consistency across channels, Promotion engine | **Medium** |
| **Clinics** | Appointments, Patient records, Basic billing | Healthcare (modified), CRM, Accounting | Manufacturing, Stock (complex), Projects | Patient Queue, Prescription, Lab Request | Appointment reminders, Insurance touchpoints | **Medium** |
| **Service Companies** | Ticketing, Dispatch, Van inventory, Invoicing | Support, Field Service, Stock, Selling | Manufacturing, HR (Complex), Assets | Service Ticket, Van Load Sheet, Maintenance Contract | Tech routing/dispatch, Completion evidence $\to$ Invoice generation | **Low-Medium** |
| **Professional Services** | Retainer mgmt, Timesheets, Utilization tracking | Projects, HR, Accounting, Selling | Manufacturing, Stock, POS | Project Retainer, Resource Planner | Billable hours $\to$ Invoice, Resource utilization reporting | **Low** |
| **Small Mfg / Job Shops** | Quote-to-Order, Scheduling, WIP tracking, Job Costing | Manufacturing, Stock, Selling, Quality | HR (Complex), POS, Healthcare | Machine Maintenance Log, Shift Schedule, Quality Checkpoint | Production Plan $\to$ Material Request, Job Card timer hooks | **High** |

## 4. Canonical Extension Patterns
To maintain the "Extend, Don't Modify" rule, the following technical patterns are identified:

*   **Vertical Profile Control:** A central DocType ("Vertical Profile") controls enabled domains, hidden modules, workspace configuration, and field visibility.
*   **Custom Fields:** Extensive use of `Custom Field` records on standard DocTypes (e.g., adding "Retainage %" to Sales Invoice or "Variant Specs" to Item).
*   **Hooks & Events:**
    *   **DocEvents:** Intercepting `on_submit` or `on_validate` for specific logic (e.g., Job Card timers, Stock Entry validation).
    *   **Whitelisted Methods:** exposing specific logic in the manufacturing or construction modules to front-end apps.
*   **Custom DocTypes:** Creating new entities for vertical-specific data that doesn't fit standard models (e.g., `RFI`, `Daily Site Report`).
*   **Workflow Overrides:** Defining industry-specific states (e.g., RFI states: *Draft $\to$ Open $\to$ Answered $\to$ Closed*) replacing standard approval flows.
*   **Print Formats:** Custom Jinja templates for industry-standard documents (e.g., AIA G702/G703 for Construction).

## 5. Data Model Foundation
**Shared Core Entities (Universal):**
*   `User`, `Role`, `Company`
*   `Item` (Goods/Services)
*   `Customer`, `Supplier`
*   `Sales Invoice`, `Purchase Invoice`
*   `Payment Entry`

**Vertical-Specific Extensions (Examples):**
*   **Construction:**
    *   `Project` (Enhanced with budget/subcontractor data)
    *   `RFI` (Request for Information)
    *   `Submittal`
    *   `Daily Log`
*   **Manufacturing:**
    *   `BOM` (Bill of Materials)
    *   `Work Order`
    *   `Job Card`
    *   `Workstation` / `Operation`
*   **Healthcare:**
    *   `Patient`
    *   `Practitioner`
    *   `Appointment`

## 6. Low-Hanging-Fruit Backlog (First 60 Days)
*Focus: High-impact, low-complexity modules that can be built as standard Custom Apps.*

1.  **Vertical Profile Engine:** Implement the configuration DocType to toggle visibility/modules.
2.  **Construction Basics:**
    *   **RFI Module:** Standalone DocType with basic workflow states.
    *   **Daily Site Logs:** Simple form for labor/weather/notes entry.
    *   **Submittals:** Document tracking with revision history.
3.  **Budget Dashboards:** Read-only views aggregating existing Project and Accounting data.
4.  **Retail/Grocery Basics:**
    *   **Quick-Key POS View:** Simplified CSS/JS overlay for standard POS.
    *   **Expiry Date Field:** Custom field on Batch/Stock Entry.

## 7. Engineering-Heavy Backlog (Later Phases)
*Focus: Complex logic requiring deep system intervention or heavy calculation.*

1.  **Retainage Accounting:** Native GL handling for holding back % of payments (requires overriding/extending standard GL Entry generation).
2.  **AIA Billing Logic:** Cumulative billing logic (G702) tracking previous applications vs. current.
3.  **Offline-First Mobile App:** Robust local storage and sync conflict resolution for field workers.
4.  **OCR / Drawing Intelligence:** Parsing PDF drawings to auto-generate RFIs or Links (requires external AI/ML services).
5.  **Advanced Scheduling:** Gantt chart parity with dedicated project management tools.

## 8. Agentic Workflow Seeds
*Reusable prompt strategies for autonomous build agents.*

**Phase 1: Structure & Setup**
*   "Create a DocType named 'Vertical Profile' with fields for `enabled_domains` (Checklist), `hidden_modules` (Text), and `default_workspace` (Link)."
*   "Create a comprehensive CSI MasterFormat list as a Tree structure in a new DocType `CSI Code`."

**Phase 2: Workflow Implementation (Construction Example)**
*   "Implement the `RFI` DocType. Fields: Subject, Question, Drawing Ref, Assignee, Workflow State. Links: Project, Task."
*   "Create a Server Script for `RFI` that sends an email notification to the `Assignee` when State changes to 'Open'."
*   "Generate a Print Format for `Submittal` that groups items by Revision Number."

**Phase 3: Analytics & Reporting**
*   "Write a SQL query to aggregate `Daily Log` labor hours by `Project` and compare against `Project Budget`."
*   "Create a Dashboard Chart showing 'RFIs by Status' for the Project workspace."

## 9. Gaps & Unknowns (For Validation Pass)
*   **Regulatory Compliance:** Specific tax/compliance rules for each vertical (e.g., HIPAA for Clinics, specific construction lien laws) are not detailed.
*   **Mobile Architecture:** The "Offline-first" requirement is stated as complex, but the specific technical stack (Flutter vs. React Native vs. PWA) is not defined.
*   **Integration Specifics:** Which specific 3rd party tools need connectors per vertical? (e.g., Procore is a competitor, but do we integrate with Revit/AutoCAD? Which LIMS for clinics?).
*   **Tenant Provisioning Scripts:** The "60-second provisioning" target requires concrete DevOps scripts (Docker/Kubernetes manifests) which are implied but not detailed.
*   **Drawing Viewer:** Technical implementation of a BIM/PDF viewer within the Desk UI is missing.
