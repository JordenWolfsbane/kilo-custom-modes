# Approved Scripts

Purpose
- Ensure only vetted automation scripts are used by Manager, Code, and Debug modes.
- Centralize approvals with risk notes and version tracking.

Scope
- Applies to files under scripts/ (e.g., .sh, .py) and Make targets that invoke them.
- Usage outside this list is prohibited for managed workflows.

Vetting baseline (standard)
- Safety: no destructive commands beyond intended scope; guard rm, dd, sudo, network mutations.
- Idempotency: safe to re-run; reversible where possible.
- Least privilege: minimal required permissions; avoid global installs.
- Secrets: never echo or write secrets; read via env only; scrub logs.
- Dry-run: provide --dry-run mode where feasible.
- Inputs: validate arguments; sensible defaults.
- Observability: concise logs; no large dumps.
- Python scripts: run bandit on the file; Shell scripts: run shellcheck if available.
- Document preconditions and side effects in script header.

Approval workflow
1. Author proposes script and purpose.
2. Security Auditor reviews and records findings.
3. If approved, add an entry to the Approved list with version hash (git blob SHA).
4. If rejected, record rationale and required mitigations; do not use until re-approved.

Change control
- Any change to an approved script requires re-approval and a new version hash.
- Breaking changes require risk reassessment and may trigger stricter review.

Usage policy
- Manager, Code, and Debug modes may invoke only scripts listed in the Approved list below.
- Use exact paths; do not inline large commands in tasks when a vetted script exists.
- Prefer --dry-run in CI or on first run in a new environment.

Approved list
- None approved yet.

Approval record template
| Name | Path | Purpose | Version hash | Reviewer | Date | Status | Notes |
| ---- | ---- | ------- | ------------ | -------- | ---- | ------ | ----- |
| example | scripts/env/verify_env.sh | Verify environment preflight checks | <sha> | security-auditor | 2025-09-09 | Approved | Supports --dry-run |

References
- Tech policy: [tech.md](.kilocode/rules/memory-bank/tech.md:1)
- Manager spec (Scripting vetting gate): [manager-spec.md](.kilocode/rules/memory-bank/manager-spec.md:1)
- Architecture gates: [architecture.md](.kilocode/rules/memory-bank/architecture.md:1)