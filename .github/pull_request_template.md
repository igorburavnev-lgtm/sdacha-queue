## What

<!-- In one or two sentences: what this PR changes for a user or for the team. -->

## Why

<!-- Where the task comes from: an issue, a review or design finding, a reglament clause (§N.M), an owner decision (D-NN). -->

## Spec change

- OpenSpec change: `openspec/changes/<id>/` (or «behaviour does not change»)
- Contract `api/openapi.yaml`: <!-- fields, codes, version; «unchanged» -->
- Generated code regenerated: <!-- backend/scripts/gen.sh, the frontend client -->

## How it was verified

- [ ] `python3 tools/check_refs.py`
- [ ] `npx -y @fission-ai/openspec@2.2.0 validate --all --strict`
- [ ] `npx -y @redocly/cli@2.85.0 lint api/openapi.yaml`
- [ ] `cd backend && uv run pytest -q && uv run ruff check . && uv run ruff format --check .` — <!-- test count; new tests; red run before implementation -->
- [ ] If the frontend changed: `cd frontend && npm run typecheck && npm run lint && npm test && npm run e2e` — <!-- CI result -->
- [ ] If design, state map or screens changed: `python3 design/check_contrast.py` and `python3 design/check_tokens.py`; `cd design && npm run shoot` — <!-- screenshot and keyboard audit result -->
- [ ] A mutation or a manual boundary check: <!-- what was broken and what went red -->

## Not done / risks

<!-- What is left for the next PR, what touches other parts (frontend, documentation). -->

<!-- Rules: AGENTS.md. One PR — one change; a defect fix and a new feature go in separate PRs. -->
