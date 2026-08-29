# Constellation Last Sync

_Last sync: 2026-08-29 — automated by Perplexity agent_

## Changes reflected in this sync

### Tower of Babel — fully hardened
- Machine layer live: `capabilities.json`, `promotion_authority.json`, `target-contract.json`, `excellence-state.json`
- Governance docs live: `ARCHITECTURE_LAW.md`, `BRANCH_POLICY.md`, `NERVOUS_SYSTEM.md`
- Scripts live: `validate_nervous_system.py`, `mastermind_sidecar.py`, `run_integrity_proof.py`
- CI pipeline live: `.buildkite/pipeline.yml` (7-step: validate → generate → build → test → receipt → nervous-system → integrity)
- 8/9 excellence gates PASS; `CANONICAL_POSITION_RESOLVED` PENDING (GlacierEQ estate link)

### Showcase cluster — crystallized (7 repos)
- README differentiated: each repo has distinct proof statement, pattern table, run commands, evidence, honest scope
- Dependabot grouped: security-first, SDK group, framework group, tooling patches, max 3 open PRs
- .gitignore hardened: `node_modules/`, `.env`, build artifacts excluded across all 7

### Repos touched in this session
`tower-of-babel` · `langchain-showcase` · `openai-showcase` · `anthropic-showcase` ·
`groq-showcase` · `stripe-showcase` · `supabase-showcase` · `vercel-showcase` ·
`mermicorn-grove` · `constellation-map` · `command-board`

## Open items

- [ ] `CANONICAL_POSITION_RESOLVED` — connect GlacierEQ estate role
- [ ] Merge 3 open Dependabot PRs on `langchain-showcase` after CI passes
- [ ] AI infra cluster (18 TypeScript repos) — README differentiation pending
- [ ] `node_modules` physically present in `langchain-showcase` tree — needs `git rm -r --cached node_modules` run locally
