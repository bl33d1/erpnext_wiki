You are on pass 2 of a wiki generation pipeline.

Input on stdin includes:
- Notion-derived strategy/context
- External evidence pack from GitHub/docs
- Pass 1 draft wiki

Task:
Expand and validate the draft into a stronger, evidence-backed industry intelligence document for ERPNext/Frappe verticalization.

Critical instructions:
1. Use and trust the provided evidence first.
2. If you have web search capability, use it to validate/add high-signal data from:
   - Official Frappe/ERPNext docs
   - Official Frappe/ERPNext GitHub repos
   - Widely used ecosystem repos (prefer open source primary sources)
3. If web search is unavailable, continue with the provided evidence and clearly mark limitations.

Required output sections:
1) What changed from pass 1 (delta summary)
2) Evidence map:
   - Claim
   - Evidence type (Notion/GitHub/Docs/Inference)
   - Source URL(s)
3) Expanded industry universe:
   - Tier A (high confidence + strong evidence)
   - Tier B (medium confidence)
   - Tier C (speculative/adjacent)
4) Industry matrix (expanded):
   - Industry
   - Core workflows
   - Existing accelerators (official/community app names)
   - ERPNext module profile (emphasize/hide)
   - Required custom app surface
   - Complexity (Low/Medium/High)
   - Confidence score 1-5
5) Regionalization and compliance strategy:
   - how regional apps fit the vertical strategy
6) Canonical blueprint for a reusable "Vertical Profile Engine":
   - data model
   - profile application lifecycle
   - feature flag/tier integration
   - tenant provisioning implications
7) Risks and anti-patterns
8) Inputs needed for final pass 3

Style constraints:
- Prefer concrete repo/app/module names over generic statements.
- Explicitly separate "evidence-backed" vs "inferred" content.
- Optimize for eventual use by coding agents and autonomous workflow orchestration.
