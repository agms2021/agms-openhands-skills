---
name: agms-full-project-audit
description: Perform an end-to-end project audit from requirements and design through architecture, data, APIs, agents, security, testing, operations and release.
---
# AGMS Full Project Audit
Read the canonical Master File first; treat it as the single source of truth. Do not modify protected projects without authorization.
Audit in one pass:
1. Repository, branch, commit, working tree, instructions, README, setup and environment.
2. PRD, journeys, acceptance criteria, design, accessibility and responsive behavior.
3. Architecture, boundaries, dependencies, state, offline/online behavior and failure modes.
4. Database schema, migrations, constraints, indexes, RLS, backups and integrity.
5. API contracts, validation, versioning, idempotency, errors, rate limits and compatibility.
6. Authentication, authorization, RBAC, sessions, OTP, secrets, encryption and threat model.
7. Agent prompts, tool permissions, MCP, integrations, retries, timeouts and auditability.
8. Web/Android parity, role permissions and persistence.
9. Unit, integration, contract, UI, E2E, regression, accessibility and security tests.
10. CI/CD, builds, deployment protection, rollback, monitoring and release evidence.
11. Documentation, runbooks, reproducibility and ownership.
Separate verified facts, inferred risks and unknowns. Rank defects with evidence, affected files, impact and root cause. Where authorized, apply safe fixes and verify; do not stop at findings. Batch related fixes and avoid repeated APK builds. Never force-push, merge protected PRs, change production secrets or run destructive migrations without authorization.
Output: executive summary, scope/commit, findings, fixes, tests, unresolved risks, readiness and next actions.