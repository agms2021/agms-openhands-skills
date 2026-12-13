---
name: agms-database-migration
description: Design, review, apply and verify schema changes for Supabase/PostgreSQL, SQLite and Android Room, including RLS and migration failures.
---
# AGMS Database and Migration Engineering
1. Read Master File, schema, migration history, environment and deployment state.
2. Identify engine and target: local, preview, staging or production.
3. Define schema delta and backward/forward compatibility.
4. Inspect naming/order collisions, partial application, dependencies and protected migrations.
5. Design idempotent migrations where feasible, with constraints, indexes, backfill and rollback/forward repair.
6. For Supabase, verify RLS, grants, security-definer functions, search_path and Edge Function dependencies.
7. For Room/SQLite, verify entities, DAOs, DB version, migration paths and offline data preservation.
8. Apply only to explicitly authorized environment.
9. Read back remote schema and migration history; run integrity and permission tests.
10. Record filename, checksum/commit, target, result and verification evidence.
Never assume local migration is remotely applied or trust CLI exit status alone. Do not edit protected baseline/auth migrations without authorization. Production changes require backup, rollback plan and target confirmation. Never expose secrets or personal data.
Output: schema delta, risks, plan, commands, read-back evidence, tests and rollback/repair plan.