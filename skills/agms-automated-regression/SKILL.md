---
name: agms-automated-regression
description: Build and run focused regression suites for AGMS web, Android, API, database, auth, sync and notifications.
---
# AGMS Automated Regression
1. Map changed behavior to acceptance criteria and dependencies.
2. Run narrowest layer first: static, unit, component, contract, integration, UI, E2E, device.
3. Cover success, validation, permission denial, network loss, timeout, retry, duplicate submit, stale session, offline recovery and role boundaries as relevant.
4. Use deterministic fixtures and isolated data; never use real citizen data or production OTPs.
5. Record command, environment, commit SHA, result and useful logs/screenshots.
6. Run broader regression after focused tests pass.
7. Report flaky, skipped and blocked tests separately; never count skipped as passed.
Android: relevant Gradle unit/instrumentation/compile checks; verify Room migrations, offline drafts, sync and lifecycle when touched. Device-test permissions, GPS, notifications and background behavior when applicable.
Web/API: verify browser flows, contracts, auth/RBAC, RLS and error states. Check responsive and Marathi UI when changed. Avoid repeated APK builds; build integrated candidate only when batch is ready. Never merge/deploy without authorization.
Output: test matrix, commands, pass/fail/blocked/skipped, evidence, gaps and release recommendation.