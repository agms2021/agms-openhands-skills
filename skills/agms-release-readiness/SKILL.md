---
name: agms-release-readiness
description: Determine whether an AGMS release is production-ready across source, requirements, migrations, security, parity, tests, deployment and rollback.
---
# AGMS Release Readiness
Verify: source repo/branch/commit/clean tree/reviewed diff/PR state; canonical Master File; acceptance criteria and critical/high defects; migrations applied to intended environment and read-back verified; auth/RBAC/RLS/secrets/OTP/permissions/dependencies; API compatibility; Web-Android parity and phased exceptions; unit/integration/contract/regression/device/browser tests; reproducible build/version/signing/provenance; deployment target/environment/protection/health; logs/monitoring/alerts/rollback/owner; release notes/known issues/migration record/support.
Hard stops: unapplied/unverified production migration; unmitigated critical/high security issue; broken auth; required parity incomplete; failed required CI; unknown artifact provenance/signing; no viable rollback for risky change.
Decision: READY / NOT READY / READY WITH EXPLICIT EXCEPTIONS. Include evidence per gate, blockers, owner, rollback and exact next action. Never claim live release without deployment verification.