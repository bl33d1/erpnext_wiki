# ERPNext/Frappe Verticalization Intelligence (Pass 2)

## 1. Delta Summary (Changes from Pass 1)
*   **Official Vertical Apps Status:** Significant shift in assumptions regarding official support. `frappe/healthcare` has been externalized to `earthians/marley` and is FHIR-native. `frappe/hospitality` is **archived/dead**, shifting the strategy for hotels/property to community forks or generic "Property Management" logic. `frappe/education` remains active.
*   **Construction Strategy Pivot:** Confirmed no official "Construction" app exists. The strategy now explicitly pivots to `revant/civil_contracting` as the foundational community accelerator, rather than building from scratch.
*   **Retail/Grocery Accelerators:** Replaced generic "POS" references with specific, high-adoption community leaders: `POSAwesome` (Vue.js) and `POSNext`.
*   **Compliance Layer:** Validated existence of mature regional compliance packs (`india-compliance`, `zatca_erpgulf`) which function as critical "horizontal" dependencies for verticals in those regions.

## 2. Evidence Map

| Claim / Insight | Evidence Type | Source / Repository |
| :--- | :--- | :--- |
| **Healthcare is active but external** | GitHub/Docs | `earthians/marley` (formerly `frappe/healthcare`) |
| **Hospitality is dead/archived** | GitHub | `frappe/hospitality` (Status: Archived Oct 2023) |
| **Education is active** | GitHub | `frappe/education` (Active, v15 releases) |
| **Civil/Construction base exists** | Community Repo | `revant/civil_contracting` |
| **Retail has strong Vue.js POS** | Community Repo | `yrestom/POS-Awesome` |
| **ZATCA (Saudi) is solved** | Community Repo | `ERPGulf/zatca_erpgulf` |
| **India Compliance is solved** | Community Repo | `resilient-tech/india-compliance` |
| **Vertical Profiles need custom engine** | Inference | No standard "Profile" app found; `Workspace` API exists |

## 3. Expanded Industry Universe

### Tier A: High Confidence (Proven Accelerators Available)
*These verticals have mature codebases (official or high-star community) that can be deployed immediately.*
1.  **Education** (Official `frappe/education`)
2.  **Healthcare** (External `earthians/marley` - Note: High complexity FHIR model)
3.  **Retail / Grocery** (Community `POSAwesome` + ERPNext Stock)
4.  **Civil Contracting** (Community `revant/civil_contracting`)

### Tier B: Medium Confidence (Logical Extensions)
*These requires assembly of generic modules + 20-30% custom code.*
1.  **Professional Services** (Core ERPNext Projects + HR is strong; needs minor UX tweaks).
2.  **Property Management** (Fragmented community apps like `Real-Estate-ERPNext-App` exist but quality varies; logically replaces Hospitality).
3.  **Manufacturing Job Shops** (Core Manufacturing is strong; needs "Shop Floor" tablet simplification).

### Tier C: Speculative / High Effort
*These require building core data structures from scratch.*
1.  **Automotive / Fleet** (Fleet app exists but is simple; full dealer management is complex).
2.  **Legal / Case Management** (No strong signal; would need total custom app).

## 4. Industry Matrix (Expanded & Validated)

| Industry | Core Workflows | Proven Accelerators (Repos) | ERPNext Profile | Complexity | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Construction** | BOQ, Measurement Sheets, Subcontracting | `revant/civil_contracting` (Base), `erpgulf` (Regional) | **Hide:** Manufacturing, Support, CRM. **Show:** Projects, Buying, HR. | High | 4/5 |
| **Grocery / Supermarket** | Fast Checkout, Expiry, Scales | `yrestom/POS-Awesome` (Vue POS), `POSNext` | **Hide:** Projects, Mfg, Quality. **Show:** Stock, POS, Accounts. | Medium | 5/5 |
| **Retail (Fashion)** | Variants, Loyalty, Returns | `POSAwesome`, `frappe/loyalty` | **Hide:** Projects, Assets. **Show:** CRM, Stock (Variants), POS. | Medium | 5/5 |
| **Education** | Admissions, Fees, LMS | `frappe/education`, `frappe/lms` | **Hide:** Mfg, Stock, Projects. **Show:** Education, Accounts. | High | 5/5 |
| **Healthcare** | Patient, Lab, Inpatient | `earthians/marley` | **Hide:** All standard ERP except Accounts/HR. **Show:** Healthcare. | Very High | 4/5 |
| **Property / Rentals** | Lease Mgmt, Maintenance, Tenant Billing | `Real-Estate-ERPNext-App` (Audit required) | **Hide:** Mfg, Quality. **Show:** Assets, Support (Maintenance), Accounts. | Medium | 3/5 |
| **Prof. Services** | Timesheets, Expenses, Invoicing | Core (Projects + HRMS) | **Hide:** Stock, Mfg, POS. **Show:** Projects, HR, Payroll. | Low | 5/5 |
| **Small Mfg** | Job Cards, Planning, BOM | Core (Mfg + Quality) | **Hide:** POS, Healthcare. **Show:** Mfg, Stock, Assets. | High | 5/5 |

## 5. Regionalization & Compliance Strategy
*Insight: "Verticals" are global, but "Compliance" is local. The architecture must layer these.*

**Layering Strategy:**
1.  **Base Layer:** ERPNext Core (Financials, Stock).
2.  **Vertical Layer:** The Industry Profile (e.g., Construction) $\to$ controls UI/Workflows.
3.  **Compliance Layer:** The Regional App (e.g., `india-compliance`) $\to$ controls Tax/Reporting.

**Key Compliance Packs (Validated):**
*   **India:** `resilient-tech/india-compliance` (GST, e-Waybill, e-Invoice).
*   **Saudi Arabia (KSA):** `ERPGulf/zatca_erpgulf` (ZATCA Phase 2 XML/PDF generation).
*   **Germany:** `efeone/one_compliance` (Basic GoBD helpers).
*   **Switzerland:** `libracore/erpnextswiss`.

*Implication:* A "Construction" workspace in Saudi Arabia must install: `ERPNext` + `Civil Contracting` + `ZATCA Integration`.

## 6. Canonical Blueprint: "Vertical Profile Engine"
*Since no standard app exists, this is the technical specification for the "Profile Engine" to be built as a Custom App.*

### Data Model: `Vertical Profile` (DocType)
*   **Modules to Hide:** Table (`Module Def` Link).
*   **Default Workspace:** Link (`Workspace`).
*   **Enabled Domains:** Table (`Domain` Link).
*   **Role Configuration:** Table mapping standard Roles to simplified Vertical Roles.

### Logic & Hooks (`hooks.py`)
1.  **`boot_session`**:
    *   Fetch `Vertical Profile` from the active Tenant/Site config.
    *   Inject a global JS object `frappe.boot.vertical_profile`.
2.  **`has_permission` (Monkey Patch/Override)**:
    *   Intersect user permissions with `Vertical Profile` "Hidden Modules" to forcefully deny access to irrelevant DocTypes (e.g., hide `BOM` for a Retail profile even if the user has System Manager rights).
3.  **`on_login`**:
    *   Redirect user to `vertical_profile.default_workspace` instead of `/app/home`.

### Tenant Provisioning
*   **Environment Variable:** `VERTICAL_PROFILE=construction`
*   **Install Script:**
    ```bash
    # Example for Construction
    bench get-app https://github.com/revant/civil_contracting
    bench --site site1.local install-app civil_contracting
    # Apply Profile Config
    bench --site site1.local execute vertical_profile.utils.apply_profile --args "construction"
    ```

## 7. Risks & Anti-Patterns
1.  **"Zombie" Official Apps:** Relying on `frappe/hospitality` or `frappe/agriculture` is a risk as they are unmaintained. *Mitigation:* Always check "Last Commit" date; prefer active community forks.
2.  **Over-Modifying Core:** Modifying `Sales Invoice` directly to add "Construction" fields prevents updates. *Mitigation:* Use `Customize Form` fixtures or independent DocTypes linked via Dynamic Links.
3.  **Dependency Hell:** A `Construction` app that depends on `HRMS` and `Manufacture` might break if Frappe refactors those apps. *Mitigation:* Keep dependencies loose; use conditional imports.

## 8. Inputs Needed for Pass 3 (Final Wiki Generation)
1.  **Integration Specifics:** Need to confirm if `revant/civil_contracting` handles AIA (American Institute of Architects) billing format, or if that is a gap requiring custom Jinja templates.
2.  **Mobile Strategy:** Technical choice for "Field Apps" is still open. Should we recommend `Frappe Mobile` (generic) or a specific Flutter template?
3.  **Screenshots/Schemas:** To make the wiki usable, we need schema diagrams for the key "Missing" DocTypes (`Daily Log`, `RFI`). (Agent can generate PlantUML/Mermaid for these in the final pass).
