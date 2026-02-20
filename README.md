# ERPNext Wiki Artifacts

## Primary document
- `ERPNext_Frappe_Industry_Wiki.md`
  - Refined implementation guide for ERPNext/Frappe verticalization.
  - Includes architecture, industry catalog, profile examples, agent workflows, prompt templates, roadmap, risk register, expanded "Industry Expansion Atlas", and a multi-pass Gemini-ranked Top-5 ROI shortlist (with stress-test reranking and kill criteria).

## Execution pack (manual design, no Gemini-generated content)
- `app_boundary_design_primary_secondary.md`
  - App boundaries and domain architecture for:
    - Primary bet: Automotive Workshop Chains
    - Secondary bet: Equipment Rental & Tool Hire
- `sprint_backlog_3_sprints_primary_secondary.md`
  - First 3 sprint backlogs (implementation-ready), with IDs, acceptance criteria, story-point sizing, and go/no-go KPIs.

## Supporting context
- `notion_context.md`
  - Raw structured synthesis from Notion pages.
- `external_context.md`
  - External context from GitHub/docs signals.
- `validation_context.md`
  - Live status checks (repo activity/archive/release snapshots).

## Generation pipeline references
- `pass1_prompt.md`, `pass1_output.md`
- `pass2_prompt.md`, `pass2_output.md`
- `pass3_prompt.md`

## Recommended next execution steps
1. Pick one target profile from `ERPNext_Frappe_Industry_Wiki.md` Section 6.
2. Create a repo-level implementation board with tracks:
   - profile engine
   - vertical app surface
   - QA/provisioning
3. Run agent recipes from Section 9 in order.
4. Re-run source validation before major implementation milestones.
