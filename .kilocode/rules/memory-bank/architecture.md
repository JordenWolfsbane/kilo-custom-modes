# Architecture: Kilo-Code Manager Mode

System components
- Orchestrator mode delegates tasks to Manager
- Manager mode sequences specialist modes and enforces gates
- Specialist modes: architect, pytest-engineer, junior-code, senior-code, debug, code-simplifier, security-auditor, docs-specialist, code-reviewer
- Tools used: new_task for delegation, update_todo_list for tracking, attempt_completion for step closure, switch_mode for user-approved transitions

Source code paths
- .kilocode/rules/memory-bank
- manager_config
- readonly/marketplace

Key decisions
- Gate-driven state machine with explicit artifacts
- Idempotent execution that resumes from last passing gate
- Minimal prompts with opinionated defaults
- Branch and PR discipline enforced before completion

Delegation contract
Inputs provided to each specialist
- Task scope, goals, constraints
- Relevant repository context and paths
- Links to prior artifacts
Required outputs returned by each specialist
- Concise attempt_completion result
- Files changed and rationale when applicable
- Gate specific artifacts listed below
Storage conventions
- Persist artifacts in memory bank and repository as appropriate

Gates and artifacts
- Architect gate: plan.md or todo list updated, acceptance criteria, risks
- Scripting vetting gate (conditional): scripts reviewed by Security Auditor; approved list updated in [approved-scripts.md](.kilocode/rules/memory-bank/approved-scripts.md:1)
- Pytest engineer gate: initial tests committed, test plan summary
- Code gate 1: feature branch created, vertical slice implemented, tests passing locally
- Debug gate: failure analysis notes and fixes, tests green
- Code gate 2: feature completed, coverage maintained
- Code simplifier gate: refactor summary with no behavior change
- Security auditor gate: risk rating, issues list, mitigations or waivers
- Docs specialist gate: docs updated, changelog entry, usage notes
- Code reviewer gate: review findings addressed
- PR submission gate: PR opened with checklist and links to artifacts

Error handling and idempotency
- On failing tests, loop Debug then Code
- On high risk security, require mitigation or waiver and loop Security
- All gates are re-runnable and side effect safe

Security posture
- Least privilege by default
- No secrets stored outside approved places
- Avoid new dependencies without review

Diagram

```mermaid
graph TD
Start[Task from Orchestrator] --> A[Architect plan and criteria]
A --> S{Scripts needed}
S -->|Yes| SCRIPT[Scripting vetting by Security Auditor]
SCRIPT --> T[Pytest engineer tests]
S -->|No| T[Pytest engineer tests]
T --> C1[Code minimal slice branch-created]
C1 --> D{Tests green}
D -->|No| DBG[Debug diagnose and stabilize]
DBG --> C1
D -->|Yes| C2[Code complete feature]
C2 --> SIMP[Code simplifier refactor]
SIMP --> SEC[Security auditor review]
SEC --> G{Risk acceptable}
G -->|No| MIT[Mitigate risks]
MIT --> SEC
G -->|Yes| DOCS[Docs specialist updates]
DOCS --> REV[Code reviewer pre-PR]
REV --> PR[Open PR with artifacts]
PR --> END[Done]
```

Acceptance criteria summary
- Tests planned and passing
- Security items addressed
- Docs updated
- PR opened with checklist and artifacts