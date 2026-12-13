---
name: agms-security-audit
description: Audit AGMS security across identity, RBAC/RLS, APIs, secrets, storage, Android data protection, dependencies and supply chain.
---
# AGMS Security Audit
Review identity (registration, login, Google OAuth, mobile/password, OTP, sessions, recovery); authorization (role resolution, server enforcement, RBAC, village/tenant boundaries); database (RLS, grants, service-role exposure, security-definer, search_path); APIs (auth, validation, object-level authorization, rate limits, replay/idempotency, CORS, error disclosure); secrets (environment, APK, CI logs, source control, deployments); Android (exported components, deep links, WebView, local storage, backups, screenshots, network security); dependencies/build (vulnerabilities, provenance, signing, CI permissions); agents/MCP (least privilege, allowlists, approvals, prompt injection, audit logs).
For every finding include severity, evidence/path, exploitability, impact and concrete remediation. Separate verified vulnerabilities from hypotheses. Never print secrets or citizen data. Preserve approved auth rules and protected migrations. Do not change production controls without authorization.
Output: threat model, findings, remediation, verification tests and residual risk.