You are generating the FINAL deliverable.

Input on stdin includes:
- Notion context
- External context
- Validation context (live repo status checks)
- Pass 1 and Pass 2 drafts

Task:
Produce a production-ready markdown wiki for ERPNext/Frappe verticalization that the user can later use to drive agentic application-building workflows.

Output target:
- Return ONLY the final wiki markdown.
- Use concise, practical language.
- Prefer evidence-backed claims; tag speculative statements as "Inference".

Required structure:
1. Title + Purpose
2. How to use this wiki for agentic builds
3. Current platform snapshot (versions + ecosystem reality as of 2026-02-19)
4. Verticalization reference architecture
   - Vertical Profile Engine (data model + lifecycle)
   - Tiering model (micro/growing/advanced)
   - Multi-tenant provisioning model
5. Industry catalog (main section)
   - Split into:
     - A) Core-ready industries (high confidence)
     - B) Build-next industries (medium confidence)
     - C) Long-tail opportunities (lower confidence)
   - For each industry include:
     - business workflows
     - ERPNext module profile (emphasize/hide)
     - available accelerators (official/community repos)
     - custom app surface required
     - complexity + confidence
6. Special deep-dive: Construction vertical blueprint
   - data model
   - workflow stack (RFI, submittals, daily log, pay apps, retainage)
   - phased implementation plan (MVP -> Scale)
7. Cross-cutting compliance/regionalization strategy
8. Reusable agent workflow recipes
   - Discovery agent
   - Data model agent
   - Workflow/automation agent
   - UI/workspace agent
   - QA/regression agent
   - Deployment/provisioning agent
9. Prompt templates for running autonomous coding agents per vertical
10. 30/60/90 day roadmap
11. Risk register and anti-patterns
12. Source ledger (URLs + what each source contributed)

Quality bar:
- Make it useful as a practical build manual, not a generic essay.
- Use tables where helpful.
- Include at least one concrete profile example each for:
  - construction
  - grocery/retail
  - professional services
  - manufacturing
