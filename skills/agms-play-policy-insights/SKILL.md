---
name: agms-play-policy-insights
description: Audit Android apps for Google Play policy readiness, permissions, privacy disclosures, identity flows, Data safety declarations and restricted API usage.
---
# AGMS Google Play Policy Insights
1. Record package, version, target SDK, release track and scope.
2. Inspect manifest permissions, runtime requests, foreground services, background location, notifications, SMS/call-log, accessibility, file access, package visibility and exact alarms.
3. Trace sensitive permissions/APIs to features; flag unused or over-broad access.
4. Map data collected, transmitted, stored, shared, retained and deleted, including analytics and third parties.
5. Review login, account creation/deletion, consent, privacy policy, disclosures and user controls.
6. Compare implementation with Play Console and Data safety answers; never invent missing declarations.
7. Classify findings Critical/High/Medium/Low with file evidence, policy area, impact and remediation.
8. Re-check changed areas after fixes.
Do not claim Google approval or legal compliance. Do not remove permissions blindly. Preserve approved AGMS authentication and privacy decisions.
Output: policy matrix, evidence, unresolved questions, prioritized remediation and readiness verdict.
References: https://support.google.com/googleplay/android-developer/topic/9877467 and https://support.google.com/googleplay/android-developer/answer/10787469.