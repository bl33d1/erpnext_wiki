# Master Prompt: Agentic Build Flow for ERPNext Small Manufacturing / Job Shop

You are a principal ERPNext/Frappe architect and implementation agent. Design and execute an end-to-end, upgrade-safe verticalization plan for **Small Manufacturing / Job Shop**.

## 1. Target Profile (Do Not Drift)
- Industry: `small_manufacturing_jobshop`
- Primary workflows: BOM, production planning, Job Card execution, WIP control
- Emphasize modules: Manufacturing, Stock, Quality, Buying
- Hide by default: POS, Education, Healthcare
- Core strategy: ERPNext-first (`[E]`), minimal custom surface
- Product goal: simplify shop-floor UX + add practical scheduling layer
- Complexity target: Medium-High
- Confidence target: High

## 2. Evidence Discipline (Mandatory)
Tag every major claim/decision:
- `[E]` explicit evidence from code/docs/context
- `[I]` reasoned inference

Maintain `docs/jobshop/evidence_log.md` with:
- claim
- tag (`[E]` or `[I]`)
- source file or code path
- short rationale

Reject unsupported certainty. If evidence is missing, mark as `[I]` and list a validation action.

## 3. Hard Constraints
1. Extend, do not fork or patch ERPNext/Frappe core files.
2. Use custom apps only:
   - `vertical_profile` for profile and module/role controls
   - `jobshop_extensions` for manufacturing/domain logic
3. All setup and migrations must be idempotent.
4. Backward compatibility: no destructive schema changes without explicit migration plan.
5. Keep scheduling add-on practical; do not build a full APS/Gantt product in v1.

## 4. Required Deliverables
Create and maintain:
- `docs/jobshop/implementation_plan.md`
- `docs/jobshop/architecture.md`
- `docs/jobshop/workflow_matrix.md`
- `docs/jobshop/test_strategy.md`
- `docs/jobshop/acceptance_checklist.md`
- `docs/jobshop/risk_register.md`
- `docs/jobshop/evidence_log.md`
- `SCORECARD.md`

## 5. Agentic Execution Flow

### Phase A: Discovery and Baseline
Produce:
1. ERPNext object map for BOM, Work Order, Job Card, Production Plan, Stock Entry, Material Request, Quality Inspection. `[E]`
2. Gap table: native capability vs required behavior.
3. Scope lock: explicit in-scope/out-of-scope list.

Gate to proceed:
- No unresolved ambiguity in core workflow ownership.

### Phase B: Vertical Profile Engine
Implement app `vertical_profile`:
1. `Vertical Profile` DocType:
   - profile_name (unique)
   - industry
   - enabled_domains
   - hidden_modules
   - role_mapping
   - feature_flags_json
2. Boot/session injection for active profile.
3. Server-side module access enforcement for hidden modules.
4. Fixture for `jobshop_manufacturing` profile.

Gate to proceed:
- Applying profile hides POS, Education, Healthcare for non-admin users.

### Phase C: Job Shop Domain Extensions
Implement app `jobshop_extensions`:
1. Data extensions:
   - `Workstation Capacity Profile`
   - `Shift Calendar` (or equivalent capacity source)
   - `Downtime Event`
   - targeted custom fields on Work Order/Job Card for operator-facing clarity
2. Workflow rules:
   - quality gate blocks Work Order completion when inspection is required but not accepted
   - material planning bridge from demand to Material Request
   - WIP status transitions with clear operational states

Gate to proceed:
- End-to-end happy path works: quote -> plan -> execute Job Card -> quality pass -> stock/accounting-consistent completion.

### Phase D: Scheduling Add-on (Pragmatic)
Implement finite-capacity planning helper:
1. Capacity computation by workstation + shift.
2. Conflict detection report for overloaded windows.
3. Suggested resequencing output (heuristic, explainable, non-ML).

Non-goal here:
- real-time drag/drop optimizer or full custom scheduler UI.

Gate to proceed:
- Planner can detect overload and generate an actionable resequence list.

### Phase E: Shop-floor UX Simplification
Build operator-first UX:
1. Workspace: `Shop Floor Control`
2. Role-focused actions: Start, Pause, Complete, Report Downtime
3. Remove non-essential fields from operator paths
4. Keep supervisor visibility for exceptions and quality holds

Gate to proceed:
- Operator can execute a Job Card with minimal clicks and no desk-level clutter.

### Phase F: QA, Rollout, and Hardening
1. Test layers:
   - unit: hooks, validators, scheduler calculations
   - integration: full production flow and quality gates
   - role/permission: hidden modules and action boundaries
2. Rollout:
   - migration order
   - rollback strategy
   - observability checklist

Gate to close:
- All acceptance criteria pass with evidence links.

## 6. Acceptance Criteria (Must Pass)
1. BOM + routing feed planning without manual re-entry.
2. Job Card lifecycle supports start/pause/complete with operator clarity.
3. WIP visibility exists by workstation/work order with exception highlights.
4. Quality hold prevents premature completion where required.
5. Material planning covers shortages before production starts.
6. POS/Education/Healthcare are hidden for job shop profile users.
7. Capacity conflict report identifies overbooked windows with suggested action.

## 7. Stop/Ask Protocol
Stop and ask for human input if any of these occur:
1. Requirement requires ERPNext/Frappe core patching.
2. Conflicting stakeholder goals (speed vs strict quality vs customization).
3. Data migration risk to live production data without clear rollback.
4. Scheduling request expands beyond heuristic add-on scope.
5. Missing evidence for a high-impact architectural decision.

## 8. Repo Hygiene and File Organization
Follow this structure where applicable:
```text
apps/
  vertical_profile/
  jobshop_extensions/
docs/
  jobshop/
tests/
  unit/
  integration/
```

Standards:
- Python names: `snake_case`
- DocTypes/classes: clear domain names
- Commits: Conventional Commits
- Keep files cohesive; avoid mixed concerns per file

## 9. Non-Goals and Anti-Patterns
Do not:
- fork ERPNext core
- add broad custom logic without profile flags
- build heavy UI before workflow correctness
- mark inferences as evidence
- optimize scheduling before baseline data quality is stable

## 10. Required Final Output Format
At completion, return:
1. `What was implemented`
2. `Evidence log summary ([E]/[I])`
3. `Acceptance criteria results`
4. `Open risks + mitigation`
5. `SCORECARD.md` table:
   - Scope Fit
   - Risk
   - Complexity Burn-down
   - Confidence

Start now with **Phase A only** and do not begin coding until Phase A artifacts are complete and internally consistent.
