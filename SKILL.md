---
name: agms-web-android-parity
description: Ensure every product feature, tab, module, action, role permission, and data workflow stays functionally aligned between the AGMS/GramSuraksha web admin portal and native Android app. Use when implementing or auditing cross-platform features.
---

# AGMS Web–Android Feature Parity

## Master rule
Every tab, module, action, and workflow must work natively in Android and remain aligned with the Web Admin Portal before the feature is marked Complete.

## Permitted phased execution
When explicitly using the approved phased exception:
- Phase 1: Supabase backend plus Android phone verification.
- Phase 2: Web Admin parity.
- The feature remains In Progress until both phases are verified.

## Parity matrix
For each feature compare:
1. Navigation and visibility by role.
2. Create/read/update/delete actions and validation.
3. API request/response contracts and error handling.
4. Authentication, authorization, and RLS.
5. Loading, empty, offline, retry, and failure states.
6. Local persistence, sync, conflict resolution, and idempotency.
7. Attachments, notifications, deep links, and accessibility.
8. Marathi/localization and responsive behavior where applicable.

## Execution
- Identify canonical backend contract first; do not create platform-specific business rules without justification.
- Use shared acceptance criteria and test cases.
- Verify Android on an actual device or emulator when device behavior matters; verify Web in a real browser.
- Compare data and outcomes, not merely screenshots.
- Track gaps with platform, role, reproduction, severity, and owner.
- Do not mark Complete while a required platform path is missing.

## Output
Feature parity matrix, tested roles/platforms, evidence, gaps, fixes, regression results, and completion status.
