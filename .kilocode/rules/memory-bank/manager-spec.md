# Manager Specification: Kilo‑Code Manager Mode

Overview
- Purpose: Enforce an end‑to‑end, gate‑driven software workflow by delegating tasks from Orchestrator to specialist modes with explicit inputs/outputs and acceptance criteria.
- Domain: Software engineering with Python and JS/TS.
- Outcome: Open PR on a feature branch with green CI (unit+lint+type+secrets), docs and security audit complete, and reviewer sign‑off.

Defaults and policies (selected)
- Branch naming: feature/{ticket}-{slug} (e.g., feature/ML-1234-new-dataset-loader)
- CI required checks (must be green before PR gate passes):
  - unit: pytest with coverage (target ≥ 80% unless repo overrides)
  - lint: ruff (fail on warnings), black --check, isort --check-only (projects may relax)
  - type: mypy (strictness per repo)
  - secrets: detect-secrets and/or gitleaks
- Security audit strictness: standard
  - SAST: bandit on Python sources
  - Review of secrets-scan output
  - Strict mode (optional): add pip-audit, license policy, IaC scans

State machine and gates
1) Architect gate
- Inputs: problem brief, repo context (paths/branch base), constraints, priorities.
- Outputs (artifacts):
  - Plan and acceptance criteria in [architecture.md](.kilocode/rules/memory-bank/architecture.md:1) and TODOs via update_todo_list
  - Risks and assumptions
- Acceptance: Clear scope, risks listed, actionable TODOs prepared.

Scripting vetting gate (conditional)
- Inputs: proposed scripts and their intended usage.
- Outputs:
  - Scripts vetted by Security Auditor; findings recorded
  - Approved list updated in [approved-scripts.md](.kilocode/rules/memory-bank/approved-scripts.md:1)
- Acceptance: High-risk scripts blocked or mitigated; approved list updated.

2) Pytest Engineer gate
- Inputs: plan, acceptance criteria, repo testing conventions.
- Outputs:
  - Initial tests committed to establish target behavior and guardrails
  - Test plan summary (coverage goals, critical paths, edge cases)
- Acceptance: Tests run locally; early failures inform implementation.
- Note: pytest-engineer edits tests only. For Python tests, either:
  - Temporarily delegate test authoring to code mode; or
  - Update pytest-engineer to include Python tests (allow tests/**/test_*.py and *_test.py).

3) Code gate (repeat for each vertical slice)
- Inputs: plan, failing/pending tests indicating desired behavior.
- Outputs:
  - Feature branch created (feature/{ticket}-{slug})
  - Minimal vertical slice implemented
  - Commits with clear messages and small diffs
- Acceptance: Local tests pass; CI may not be green yet; vertical slice demonstrably functional.

4) Debug gate (loop if needed)
- Inputs: failing tests or runtime errors, logs.
- Outputs:
  - Failure analysis notes and targeted fixes
- Acceptance: Tests green locally; proceed to complete feature.

5) Code gate (complete feature)
- Inputs: stabilized vertical slice, full acceptance criteria.
- Outputs:
  - Feature complete with tests validating acceptance criteria
  - Coverage target met or justified
- Acceptance: All local tests pass; CI expected to pass.

6) Code Simplifier gate
- Inputs: working feature and tests.
- Outputs:
  - Refactor summary with no behavior change
- Acceptance: Tests still pass; complexity demonstrably reduced.

7) Security Auditor gate
- Inputs: code diff, dependency context, CI secrets scan results.
- Outputs:
  - bandit findings summary
  - secrets scan review (detect-secrets/gitleaks)
  - risk rating, issues list, mitigations or waivers
- Acceptance: No high-risk items without mitigation or explicit waiver.

8) Docs Specialist gate
- Inputs: final feature behavior and usage.
- Outputs:
  - Docs updated (README/CHANGELOG/tutorials as applicable)
- Acceptance: Documentation reflects new behavior and usage; links validated.

9) Code Reviewer gate
- Inputs: ready-to-review branch and artifacts.
- Outputs:
  - Review findings addressed; final nits resolved
- Acceptance: Reviewer sign‑off.

10) PR submission gate
- Outputs:
  - Open PR with checklist and links to artifacts:
    - Plan and acceptance criteria
    - Test plan summary and coverage
    - Security notes and risk rating
    - Documentation diffs
  - PR template adherence (if present)
- Acceptance: CI green on required checks; ready for merge process.

Inter‑mode contracts

Inputs provided to each specialist
- Task scope and explicit goals
- Constraints (performance, memory, latency, GPU availability)
- Repo context (paths, primary language/framework, CI info)
- Links to prior artifacts (plan, tests, diffs)
- Acceptance criteria

Required outputs returned by each specialist
- attempt_completion result with concise summary
- Artifacts (files changed, logs, diagrams, links)
- Gate‑specific deliverables per above

Allowed tools per mode (summary)
- architect: read, browser, mcp, edit Markdown only
- pytest-engineer: read, command, edit tests only (JS/TS and Python pytest)
- code: read, edit, browser, command, mcp
- junior-code: read, edit, browser, command, mcp
- senior-code: read, edit, browser, command, mcp
- debug: read, edit, browser, command, mcp
- code-simplifier: read, edit, browser, command, mcp
- security-auditor: read, command, mcp; edit Markdown for audit notes
- docs-specialist: read, command, edit docs only
- code-reviewer: read, browser

Error handling and idempotency
- On failing tests: loop Debug → Code until green
- On high security risk: require mitigation or waiver; loop Security
- Resumable: state and artifacts persisted (memory bank + repo)
- Small, frequent commits; avoid long‑lived untested changes

Python ML domain guidance
- Reproducibility: fix random seeds, pin critical versions, log environment (python, CUDA, cuDNN, driver)
- Data governance: avoid committing private datasets or checkpoints; prefer synthetic test data
- Large artifacts: use Git LFS (models) and DVC (datasets/pipelines) where appropriate
- Experiment tracking: MLflow or Weights&Biases; inject tokens via CI secrets, never commit
- GPU: ensure GPU‑conditional code paths have CPU fallbacks or are guarded in tests
- Notebook policy: keep outputs cleared in VCS; promote stable code to src/ and tests/

CI integration checklist (required)
- unit: pytest with coverage ≥ target
- lint: ruff; black --check; isort --check‑only (project policy)
- type: mypy
- secrets: detect‑secrets and/or gitleaks
- security: bandit summarized at Security Auditor gate (may run in CI or locally, but results recorded)

Artifacts and storage
- Memory bank: planning documents and specifications
- Repo: code, tests, docs, CHANGELOG, PR template
- CI: build logs and check statuses referenced in PR
- Security: audit notes stored as Markdown in repo or memory bank

Delegation message templates (for new_task)

Template: architect
- Goal: Clarify scope, risks, acceptance, produce actionable plan.
- Message skeleton:
  - Scope and constraints
  - Repo context and base branch
  - Required outputs: plan with acceptance criteria, risks, updated TODO
  - Acceptance: actionable TODOs and risks captured

Template: pytest-engineer
- Goal: Define strategy and author initial tests.
- Message skeleton:
  - Plan and acceptance criteria
  - Test framework and file locations
  - Coverage goals; critical paths; edge cases

Template: code (vertical slice then complete)
- Goal: Implement minimal vertical slice, then full feature.
- Message skeleton:
  - Branch naming and creation requirement (feature/{ticket}-{slug})
  - Constraints (perf, memory, GPU)
  - Commit discipline (small, focused)
  - Acceptance: local tests green; then complete feature matching criteria

Template: debug
- Goal: Diagnose and stabilize failures.
- Message skeleton:
  - Recent failing logs/tests
  - Hypotheses and logging plan
  - Acceptance: failing case isolated and fixed, tests green

Template: code-simplifier
- Goal: Refactor without changing behavior.
- Message skeleton:
  - Areas of high complexity
  - Constraints: no API changes unless approved
  - Acceptance: tests pass; complexity reduced

Template: security-auditor
- Goal: Summarize security posture for diff.
- Message skeleton:
  - Run bandit, review secrets scan
  - Provide risk rating, issues list, mitigations/waivers
  - Acceptance: no high‑risk items unaddressed

Template: docs-specialist
- Goal: Update docs/changelog/usage notes.
- Message skeleton:
  - Summary of behavior change
  - Files to update and examples to include
  - Acceptance: docs accurate and linked in PR

Template: code-reviewer
- Goal: Pre‑PR review and nits.
- Message skeleton:
  - Review scope and priorities (correctness, security, maintainability, performance)
  - Acceptance: findings addressed, ready for PR

Rollout plan and PR workflow
- Step 1: Initialize memory bank files ([product.md](.kilocode/rules/memory-bank/product.md:1), [architecture.md](.kilocode/rules/memory-bank/architecture.md:1), [tech.md](.kilocode/rules/memory-bank/tech.md:1), [manager-spec.md](.kilocode/rules/memory-bank/manager-spec.md:1), context/tasks)
- Step 2: Add/adjust CI to enforce required checks
- Step 3: Implement Manager and Security Auditor YAML modes (next step)
- Step 4: Test E2E on a small feature; record artifacts
- Step 5: Iterate strictness or branch policy as needed

Acceptance criteria for Manager
- Documents exist and accurately reflect policies and workflow
- Delegation templates ready
- CI required checks documented and enforced
- Security audit notes and process defined
- PR artifacts structured and linked

Open items
- Draft YAMLs: manager_config/manager.yaml, manager_config/security-auditor.yaml
- PR template alignment (if repo uses one)