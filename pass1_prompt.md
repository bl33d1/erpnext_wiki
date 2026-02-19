You are creating a strategic knowledge base for building ERPNext/Frappe industry variants.

Use ONLY the context provided on stdin for this pass. Do not introduce external facts yet.

Goal:
Produce a rigorous DRAFT wiki blueprint focused on industry verticalization of ERPNext/Frappe, with construction as a deep reference case.

Required output structure:
1) Executive framing (5-10 bullets)
2) Industry taxonomy from the provided context
3) Industry-by-industry profile table with columns:
   - Industry
   - Core workflows
   - ERPNext modules to emphasize
   - Modules to hide/de-emphasize
   - Key custom DocTypes
   - Key workflows/automations
   - Estimated complexity tier (Low/Medium/High)
4) Canonical extension patterns (custom fields, hooks, class extensions, custom DocTypes, custom UI, print formats, GL logic)
5) Data model foundation reusable across industries (shared entities + vertical-specific entities)
6) Low-hanging-fruit backlog (first 60 days)
7) Engineering-heavy backlog (later phases)
8) Agentic workflow seeds:
   - Convert the plan into reusable agent tasks/prompts
   - Include sequencing for MVP and scale phases
9) Gaps/unknowns that must be resolved in web/GitHub validation pass

Requirements:
- Be explicit about what comes from context vs inferred design.
- Prefer concrete module/workflow names over generic language.
- Optimize for a future wiki that will guide autonomous coding agents.
- Use markdown headings and concise tables.
