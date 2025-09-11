# Product: Kilo-Code Manager Mode

Purpose: A custom manager mode that takes tasks from the Orchestrator and enforces disciplined, end‑to‑end software engineering workflow across specialized modes.

Why this exists
- Complex feature work often skips best practices under time pressure
- Tests, branches, docs, security checks, and reviews are inconsistently applied
- The Orchestrator delegates broadly; Manager sequences the specialist modes with explicit gates and artifacts

Primary users
- Orchestrator (upstream delegator)
- Maintainers/developers (operators who review gates and results)
- Repositories and CI systems : Github (integration targets)

Core outcomes
- Every significant change lands as a PR on a feature branch with:
  - Planned tests and passing CI
  - Documented changes and rationale
  - Security audit summary
  - Code simplified where appropriate
  - Review notes and sign‑off criteria

Problems it solves
- Ad‑hoc code edits without tests or branches
- Diffuse accountability across specialists
- Incomplete documentation and PR templates
- Missing or late security review
- Inconsistent review quality and acceptance criteria

How it should work (high‑level)
- Inputs:
  - Task from Orchestrator with scope, goals, and constraints
  - Repository context (paths, branch base), CI info, and priorities
- Process (state machine):
  1. Architect: clarify scope, risks, acceptance criteria; produce plan and TODOs
  2. Scripting vetting (conditional): vet scripts and update approved list before implementation
  3. Pytest Engineer: define test strategy and initial tests
  4. Code: implement minimal vertical slice; create/commit on feature branch
  5. Debug: diagnose failures; loop until green
  6. Code (round 2): complete feature; maintain passing tests
  7. Code Simplifier: refactor for clarity without behavior changes
  8. Security Auditor: assess diffs; propose mitigations
  9. Docs Specialist: update docs, changelog, usage notes
  10. Code Reviewer: pre‑PR review; address findings
  11. PR Submission: open PR with checklist and artifacts
- Outputs:
  - Open PR URL
  - Test results and coverage summary
  - Security notes and risk rating
  - Documentation diffs
  - Manager execution report (linked in memory bank)

Gating and acceptance
- Each step emits artifacts; next step blocked until gate passes
- Failure paths:
  - Test failures loop to Debug then Code
  - Security high‑risk findings require mitigation or explicit waiver
- Final acceptance requires green tests, addressed security items, docs updated, and reviewer sign‑off

User experience goals
- Minimal prompts; propose defaults with clear opt‑in/opt‑out
- Transparent logs and links to artifacts
- Idempotent: safe to restart; resumes from last passing gate
- Configurable strictness levels (e.g., audit: standard vs strict)

Constraints and boundaries
- Uses Kilo Code tools and mode permissions; no hidden side effects
- Respects repository policies and branch protection
- Does not change public APIs without explicit approval
- Avoids introducing new dependencies without review

Non‑functional requirements
- Reliability: persists state in memory bank context and PR artifacts
- Security: default to least‑privilege; store secrets only in approved places
- Performance: aim to converge with minimal loops; prefer small diffs and frequent commits

Success metrics
- % of changes merged via Manager pipeline
- Median cycle time from task to PR open/merge
- Defect escape rate post‑merge
- PRs missing docs or tests: target 0

Out of scope (non‑goals)
- Replacing Orchestrator; Manager implements the workflow it is given
- Directly merging PRs without human approval where required
- Managing infra/provisioning outside the repository scope

Initial integration targets
- Custom modes live under [manager_config](manager_config/manager.yaml:1): [manager.yaml](manager_config/manager.yaml:1), [pytest-engineer.yaml](manager_config/pytest-engineer.yaml:1), [security-auditor.yaml](manager_config/security-auditor.yaml:1)
- Aggregated export at [custom_modes.yaml](readonly/marketplace/custom_modes.yaml:1) — read-only export; sources live under [manager_config](manager_config/manager.yaml:1)
- Add junior-code and senior-code modes

Open questions
- Default branch naming scheme and PR template
- CI signal sources and required checks list
- Security policy baseline to enforce (e.g., SAST tools, secrets scan)