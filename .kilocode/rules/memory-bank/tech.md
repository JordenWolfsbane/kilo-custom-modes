# Tech: Kilo‑Code Manager Mode

Purpose
- Capture technologies, tooling, constraints, and operational policies for the Manager workflow, tuned for Python ML development.

Primary domain and stack
- Domain: Python ML (fine‑tuning, agentic AI, evaluations, human feedback)
- Languages: Python 3.10+ (primary), YAML (workflows), Markdown (docs)
- OS target: Linux
- GPUs: Supported where available; treat CUDA/cuDNN setup as environment concern, not repository concern

Core developer tooling (recommended)
- Testing: pytest, pytest‑cov, hypothesis (property tests, optional), tox or nox (optional)
- Lint/format: ruff (lint), black (format), isort (imports)
- Types: mypy (strictness configurable per repo)
- Security/SAST: bandit (standard baseline)
- Secrets scan: detect‑secrets (pre‑commit) and/or gitleaks (CI)
- Packaging: uv or poetry (preferred), or pip+venv
- Data/artifacts: Git LFS for models/artifacts, DVC for large datasets/pipelines (optional)
- Notebooks: jupyter / vscode notebooks (keep outputs cleared in VCS)

Mode capabilities and file permissions (current)
- Architect: read, browser, mcp, edit Markdown only
- Code: read, edit, browser, command, mcp
- Junior Code: read, edit, browser, command, mcp
- Senior Code: read, edit, browser, command, mcp
- Debug: read, edit, browser, command, mcp
- Pytest Engineer: read, command, edit tests only (JS/TS and Python pytest)
- Docs Specialist: read, command, edit docs only (.\*(md|mdx|txt|rst|adoc)$, README, CHANGELOG)
- Security Auditor: read, command, mcp; edit Markdown for audit notes
- Code Reviewer: read, browser

Manager workflow policies (defaults)
- Branch naming: feature/{ticket}-{slug}
  - Examples: feature/ML-1234-new-dataset-loader, feature/EXP-99-ppo-tuning
- CI required checks (must be green before PR gate passes):
  - unit: pytest with coverage (e.g., minimum 80% unless repo overrides)
  - lint: ruff (fail on warnings)
  - type: mypy (module list and strictness set per repo)
  - secrets: detect‑secrets or gitleaks (at least one must run in CI)
- Security audit strictness: standard
  - Includes bandit SAST and secrets scan review
  - Strict mode (not default) would add supply‑chain checks (pip‑audit), license policy, and infra‑as‑code scans
- Cost-tier coding policy: use junior-code by default; escalate to senior-code for complex work or when blocked prior to debug escalation

Data governance and artifacts
- Never commit raw private datasets, PII, or model checkpoints to Git history
- Use Git LFS for large, redistributable artifacts; use DVC for dataset versioning/pipelines when appropriate
- Store secrets in approved secret managers or env‑injected CI variables; do not commit .env files containing secrets
- Mask PII in logs and test data; prefer synthetic datasets for tests

Typical Python ML project conventions (recommended)
- Project structure (example)
  - src/ (library code)
  - ml/ (training, configs, pipelines)
  - data/ (not versioned, or managed via DVC)
  - tests/ (pytest test suite)
  - scripts/ (CLIs for experiments)
  - notebooks/ (outputs cleared; exploratory only)
- Config management: pydantic‑based settings or Hydra/OmegaConf for experiment configs
- Reproducibility: pin dependencies, set seeds, log environment (python, cuda, cudnn, driver)
- Experiment tracking: MLflow or Weights&Biases (optional; redact secrets/tokens)

CI/CD guidance
- Minimal job set to satisfy required checks:
  - test: run pytest with coverage report
  - lint: ruff check; black --check; isort --check‑only
  - type: mypy
  - secrets: detect‑secrets scan and/or gitleaks
- Suggested additional jobs:
  - security: bandit (SAST)
  - packaging: build wheel/sdist (sanity)
  - docs: build docs (if applicable)
- Cache pip/uv and mypy for performance; parallelize jobs by logical concern

Tool usage patterns (Kilo Code)
- Task orchestration:
  - Use new_task to delegate to specialist modes with explicit scope and acceptance criteria
  - Use attempt_completion to finalize each specialist step with a concise artifact summary
  - Use update_todo_list to track workflow gates and current state
  - Use switch_mode to change modes with rationale
- File operations:
  - Use apply_diff for surgical edits to existing files
  - Use write_to_file for new files or intentional full rewrites
  - Use read_file with line ranges for efficient context gathering
- Browsing and verification:
  - Use browser_action to verify rendered docs or local apps; always close the browser at the end

Performance and reliability expectations
- Prefer small, iterative diffs and frequent commits
- Ensure determinism: set seeds; pin versions for critical libs during evaluation phases
- Avoid long‑running commands in CI unless strictly necessary; mark flaky tests and triage them

Security baseline (standard)
- bandit run on Python sources at least once per PR (report recorded by Security Auditor gate)
- secrets scanning enforced in CI (detect‑secrets or gitleaks)
- No plaintext API keys in code, configs, or notebooks
- Review external model weights and datasets licensing before distribution

Vetted scripts workflow
- scripts/ directory hosts automation helpers; only invoke scripts listed in [approved-scripts.md](.kilocode/rules/memory-bank/approved-scripts.md:1)
- Scripts must be vetted by Security Auditor at the Scripting vetting gate before use
- Requirements: idempotent, least privilege, safe defaults, --dry-run where possible, and no secrets in logs
- Changes to scripts require re‑approval and updating the approved list with a version hash

Integrations and extensions (repo‑specific, optional)
- pip‑audit for dependency CVEs
- pre‑commit hooks (ruff, black, detect‑secrets)
- MLflow/W&B experiment logs (ensure tokens are injected via CI secrets)
- DVC remote storage configured per environment (avoid embedding credentials in dvc files)

References
- Product and workflow intent: [product.md](.kilocode/rules/memory-bank/product.md:1)
- Architecture and gates: [architecture.md](.kilocode/rules/memory-bank/architecture.md:1)
- Manager specifications (contracts, gates, artifacts): [manager-spec.md](.kilocode/rules/memory-bank/manager-spec.md:1)