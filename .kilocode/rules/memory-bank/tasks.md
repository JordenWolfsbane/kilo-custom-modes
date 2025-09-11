# Tasks: Kilo‑Code Manager Mode

This file documents repeatable workflows for building and operating the Manager pipeline. Use these as checklists.

## Implement Manager Mode YAML
Last performed: 2025-09-08 (UTC)

Files to modify:
- [manager_config/manager.yaml](manager_config/manager.yaml:1) — New file based on the draft in [mode-yaml-drafts.md](.kilocode/rules/memory-bank/mode-yaml-drafts.md:1)

Steps:
1. Create [manager_config/manager.yaml](manager_config/manager.yaml:1) with the draft content and Preset A policies:
   - Branch naming: feature/{ticket}-{slug}
   - CI required checks: unit+lint+type+secrets
   - Security audit strictness: standard
2. Ensure groups are limited to read, browser, mcp (Manager coordinates, does not edit code).
3. Include explicit operational guidelines and gate sequencing in customInstructions.
4. Validate YAML loads by the system and Manager mode is selectable.
5. Record results in [context.md](.kilocode/rules/memory-bank/context.md:1).

Important notes:
- Manager must not implement features directly; it delegates via new_task and tracks via update_todo_list and attempt_completion.

## Implement Security Auditor Mode YAML
Last performed: 2025-09-08 (UTC)

Files to modify:
- [manager_config/security-auditor.yaml](manager_config/security-auditor.yaml:1) — New file based on the draft in [mode-yaml-drafts.md](.kilocode/rules/memory-bank/mode-yaml-drafts.md:1)

Steps:
1. Create [manager_config/security-auditor.yaml](manager_config/security-auditor.yaml:1) with:
   - groups: read, command, mcp; edit limited to \.md$ for audit notes
   - Baseline tasks: run bandit; review secrets scan (detect-secrets/gitleaks)
   - Outputs: risk rating, issues list, mitigations/waivers
2. Add notes location: SECURITY_AUDIT.md in repo or memory bank entry.
3. Validate mode availability and permissions.
4. Update [context.md](.kilocode/rules/memory-bank/context.md:1) with results.

Important notes:
- Never output secrets; redact sensitive paths; keep logs minimal.

## Extend Test Engineer Mode to Support Python Tests
Last performed: 2025-09-08 (UTC)

Files to modify:
- [manager_config/pytest-engineer.yaml](manager_config/pytest-engineer.yaml:1)

Steps:
1. Replace existing edit rule to allow JS/TS and Python pytest files:
   - Use pattern: (\.(test|spec)\.(js|ts|jsx|tsx)$)|(^tests/.*/test_.*\.py$)|(^.*_test\.py$)
2. Validate that edits to tests in tests/** are permitted while source edits remain blocked.
3. Note limitation in [manager-spec.md](.kilocode/rules/memory-bank/manager-spec.md:1) until merged.

Important notes:
- If a repo uses a different Python tests layout, adjust the regex accordingly.

## E2E Dry Run of Manager Gates
Last performed: 2025-09-08 (UTC)

Goal:
- Execute the full gate flow on a trivial feature to validate Manager orchestration and artifacts.

Preconditions:
- Manager and Security Auditor modes exist.
- Test Engineer updated for Python tests or fallback plan to Code mode.

Steps:
1. Orchestrator: create a small scoped task (e.g., add a deterministic util function under src/ and tests).
2. Manager:
   - Architect gate: produce plan and TODOs; record in memory bank.
   - Test Engineer gate: add failing tests (pytest) for desired behavior.
   - Code gate 1: create branch feature/ML-0001-demo-util; implement vertical slice; get tests passing locally.
   - Debug gate: if failing, diagnose and fix; ensure tests green.
   - Code gate 2: complete feature and edge cases; maintain coverage target.
   - Code Simplifier: refactor without behavior change.
   - Security Auditor: run bandit; review secrets scan; record risk rating and issues.
   - Docs Specialist: update README or usage notes if user-facing.
   - Code Reviewer: run pre-PR review and address nits.
   - PR submission: open PR with links to artifacts and ensure required CI checks are green.
3. Capture artifacts in PR description and memory bank:
   - Links to plan, tests, security notes, docs diffs.

Test plan summary:
- Coverage target: ≥ 80% (unless repo policy overrides).
- Critical paths:
  - Manager correctly sequences gates and blocks on failures.
  - Debug loop executes until tests pass.
  - Security baseline executes and produces summary without leaking secrets.
  - Docs and review gates run before PR.
  - PR shows required checks: unit, lint, type, secrets.
- Edge cases:
  - Missing mypy or ruff in repo: document policy relaxation and CI adjustments.
  - No Python tests permission in Test Engineer: fallback to Code mode for tests in this dry run.

Acceptance criteria:
- All gates produce expected artifacts.
- Local tests pass before PR.
- Required CI checks green on PR.
- Security risks documented with rating; no high-risk unmitigated items.
- Memory bank updated with outcomes in [context.md](.kilocode/rules/memory-bank/context.md:1).

## Open PR Checklist and Workflow
Last performed: 2025-09-08 (UTC)

Checklist:
- Branch name follows feature/{ticket}-{slug}
- PR body includes:
  - Links: [architecture.md](.kilocode/rules/memory-bank/architecture.md:1), test plan summary, security notes, docs diffs
  - Summary of changes and rationale
  - Risks and mitigations
- CI required checks: unit, lint, type, secrets are all green
- Reviewer sign-off recorded

Notes:
- If repo has a PR template, ensure adherence and add artifact links under appropriate headings.

## Maintain Approved Scripts List
Last performed: 2025-09-09 (UTC)

Files to modify:
- [approved-scripts.md](.kilocode/rules/memory-bank/approved-scripts.md:1)

Steps:
1. Propose script: provide exact path (e.g., scripts/env/verify_env.sh), purpose, and confirm safe defaults (support --dry-run where feasible). Ensure script header documents preconditions and side effects.
2. Security Auditor gate: run bandit on Python scripts and shellcheck on shell scripts; record findings and risk notes.
3. Approve or reject:
   - If approved: add a row to the Approved list with version hash (git blob SHA), reviewer, date, and notes.
   - If rejected: record rationale and required mitigations; script must not be used until re‑approved.
4. Change control: any modification to an approved script requires re‑approval and a new version hash.
5. Usage policy: Manager, Code, and Debug modes may only invoke scripts listed as Approved; use exact paths and prefer --dry-run on first use or in CI.

Important notes:
- Enforce least privilege; never echo or store secrets; scrub logs.
- Keep logs concise; avoid large dumps.
- Idempotent by default; reversible where possible.

Acceptance criteria:
- context.md reflects the updated Current focus, Recent changes (summarized), and Next steps exactly as specified; "Last updated" is refreshed.
- tasks.md contains the new "Maintain Approved Scripts List" section exactly as specified.
- No unrelated changes are made; formatting and clickable link style are preserved.