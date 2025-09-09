# Context: Kilo-Code Manager Mode

Last updated: 2025-09-09 (UTC) by Manager mode

Current focus
- Execute E2E dry run of Manager gates and capture artifacts (plan, tests, security notes, docs diffs)
- Prepare PR with checklist and required checks (unit, lint, type, secrets) green
- Maintain and enforce the Approved Scripts list and vetting workflow

Recent changes
- Implemented custom modes: manager, security-auditor, pytest-engineer (Python tests enabled), junior-code, senior-code
- Aggregated modes in [custom_modes.yaml](exported_modes/marketplace/custom_modes.yaml:1)
- Seeded Approved Scripts list at [approved-scripts.md](.kilocode/rules/memory-bank/approved-scripts.md:1)

Next steps (execution order)
1. E2E dry run: execute gates on a trivial feature and record artifacts
2. Verify internal links across memory bank docs and fix any broken references
3. Open PR with checklist and links to artifacts; ensure required checks are green
4. Iterate strictness or branch policy based on results

Risks and assumptions
- Some repos may lack mypy or ruff; adjust CI or relax policy per repo
- Test Engineer mode currently limited to JS/TS; until extended, delegate Python tests to Code mode
- Security tools availability may vary in CI; allow local fallback and record results

References
- Process and gates: [architecture.md](.kilocode/rules/memory-bank/architecture.md:1)
- Policies and tools: [tech.md](.kilocode/rules/memory-bank/tech.md:1)
- Specs and templates: [manager-spec.md](.kilocode/rules/memory-bank/manager-spec.md:1)