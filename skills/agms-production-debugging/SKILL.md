---
name: agms-production-debugging
description: Diagnose and safely remediate AGMS preview or production incidents including API, auth, sync, deployment, notification and runtime failures.
---
# AGMS Production Debugging
1. Establish environment, affected release/commit, time window, impact and reproducibility.
2. Gather logs, traces, build/deployment status, API responses, database state and recent changes.
3. Redact tokens, phone numbers, OTPs, identifiers and personal data.
4. Correlate frontend, Android, backend, database and provider events into a timeline.
5. Test a root-cause hypothesis; distinguish symptom from cause.
6. Implement smallest safe remediation when authorized.
7. Add regression test or monitoring check.
8. Verify in affected environment; label unverified behavior clearly.
9. Provide mitigation/rollback if unresolved.
AGMS safeguards: use canonical WhatsApp OTP endpoint whatsapp-otp; production OTP bypass stays OFF; temporary bypass is debug-only. Do not casually alter auth master rules or protected migrations. Do not claim background push delivery without verifying trigger, payload, delivery and tray behavior. Avoid repeated APK builds. Never merge PRs or deploy production without authorization.
Output: incident, impact, timeline, evidence, root cause, fix, regression guard, verification, rollback and residual risk.