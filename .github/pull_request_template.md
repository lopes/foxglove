## Description
<!-- Provide a brief, high-level summary of your changes. Explain WHY rather than WHAT. -->

## Related Issue / Context
<!-- Link to issue, reference, or ticket (e.g. Closes #12) -->

## Type of Change
- [ ] Honeyfile Generator / Format Assembler (`src/`)
- [ ] Thinkst Canary Honeytoken Integration (`src/`)
- [ ] Campaign Planner / LLM Prompts & Schemas (`src/`)
- [ ] CLI & Configuration (`src/`)
- [ ] Test Suite (`tests/`)
- [ ] Documentation & Governance (`README.md`, `DESIGN.md`, `AGENTS.md`, `.github/`)

## Quality Checklist
- [ ] Offline test suite passes cleanly (`uv run pytest`, matching `.github/workflows/tests.yml`).
- [ ] Strict type checks pass with zero errors against `pyrightconfig.json` (Pylance/pyright strict mode; no `Any`).
- [ ] Synthetic-only test fixtures used (zero real tokens, credentials, or internal domains).
- [ ] Commit follows [Scoped Commits](https://scopedcommits.com/) convention (`<scope>: <description>`).
