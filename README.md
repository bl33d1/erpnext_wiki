# ERPNext Wiki Artifacts

## Repository structure
- `docs/wiki/`
  - Core wiki deliverables.
  - `ERPNext_Frappe_Industry_Wiki.md`
- `docs/architecture/`
  - Architecture and app-boundary design docs.
  - `app_boundary_design_primary_secondary.md`
- `docs/backlog/`
  - Execution backlogs and sprint plans.
  - `sprint_backlog_3_sprints_primary_secondary.md`
- `context/`
  - Context packs used for synthesis.
  - `notion_context.md`
  - `external_context.md`
  - `validation_context.md`
- `prompts/`
  - Prompt assets by purpose:
  - `prompts/master/` (final master prompts)
  - `prompts/pipeline/` (pass-based generation prompts)
  - `prompts/ideation/` (early brainstorm prompts)
  - `prompts/gemini/` (Gemini-specific prompts)
- `outputs/pipeline/`
  - Pipeline outputs (`pass1_output.md`, `pass2_output.md`).
- `research/gemini/`
  - Gemini research notes and pass prompts.
- `data/sources/`
  - Raw source captures (API snapshots, repo metadata, scripts).
- `reports/`
  - Operational/export reports (`notion_transfer_report.json`).

## New master prompt (Small Manufacturing / Job Shop)
- `prompts/master/master_prompt_small_manufacturing_jobshop_agentic_flow.md`
  - Generated from repo context with Gemini and tailored for:
    - BOM, planning, Job Card, WIP
    - Manufacturing/Stock/Quality/Buying focus
    - POS/Education/Healthcare hidden by default
    - Shop-floor UX simplification + scheduling add-ons
- `prompts/master/master_prompt_small_manufacturing_jobshop_agentic_flow_lean.md`
  - Fastest MVP path with strict scope control.
- `prompts/master/master_prompt_small_manufacturing_jobshop_agentic_flow_aggressive.md`
  - Expanded scheduling + orchestration path for deeper implementation.

## Gemini CLI model usage
Verified working model arguments:
- `gemini -m gemini-3-pro-preview -p 'Return exactly: ok'`
- `gemini -m gemini-3-flash-preview -p 'Return exactly: ok'`

Practical command pattern for large prompts:
- `gemini -m gemini-3-pro-preview -p "$(cat /path/to/prompt.md)"`

## Recommended next execution steps
1. Start from `prompts/master/master_prompt_small_manufacturing_jobshop_agentic_flow.md`.
2. Align scope with `docs/wiki/ERPNext_Frappe_Industry_Wiki.md` Section 6.4.
3. Build implementation tasks from `docs/architecture/` and `docs/backlog/`.
4. Re-run validation from `context/validation_context.md` before major milestones.
