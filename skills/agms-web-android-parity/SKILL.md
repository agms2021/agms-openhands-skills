---
name: agms-web-android-parity
description: Ensure every feature, tab, action, role permission and data workflow stays aligned between AGMS web admin and native Android.
---
# AGMS Web-Android Feature Parity
Every tab, module, action and workflow must work natively in Android and align with Web Admin before marking Complete.
Approved phased exception:
- Phase 1: Supabase backend plus Android phone verification.
- Phase 2: Web Admin parity.
- Until both phases pass, status remains In Progress.
Compare navigation/role visibility; CRUD and validation; API contracts; auth/RLS; loading/empty/offline/retry/failure states; persistence/sync/conflicts/idempotency; attachments/notifications/deep links/accessibility; Marathi/localization/responsive behavior.
Use shared acceptance criteria. Verify outcomes, not screenshots alone. Test Android on device/emulator when needed and Web in browser. Track gaps by platform, role, reproduction, severity and owner. Do not mark Complete while required paths are missing.
Output: parity matrix, tested roles/platforms, evidence, gaps, fixes, regression and completion status.