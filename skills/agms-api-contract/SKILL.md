---
name: agms-api-contract
description: Design and validate stable API contracts across Next.js, Supabase Edge Functions, Android Kotlin, web clients and integrations.
---
# AGMS API Contract Engineering
1. Identify consumers, authentication, roles, data ownership and compatibility.
2. Define method/path/tool, request/response schemas, errors/status, pagination, idempotency and rate limits.
3. Specify nullability, enums, timestamps/time zones, IDs, file limits and localization.
4. Define object/operation authorization and map to RLS/server checks.
5. Set versioning and backward compatibility for deployed Android and web clients.
6. Generate/update OpenAPI or JSON Schema where appropriate.
7. Test valid, invalid, unauthenticated, forbidden, duplicate, retry and boundary cases.
8. Verify web and Android use canonical contract.
9. Document rollout and deprecation.
Do not silently change field meaning/type. UI validation is insufficient. Do not expose stack traces or secrets. Preserve idempotency for submission, OTP and sync. API work is incomplete until supported clients are checked.
Output: contract, examples, error catalogue, auth matrix, compatibility, tests and rollout.