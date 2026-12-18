# Lens F: database

Load `dev-kit:supabase-postgres-best-practices` for the rules (it applies to any Postgres, not only Supabase-hosted). The access checklist below covers the PostgREST and RLS traps that skill does not spell out.

## Migration safety

- The migration applies cleanly on top of the target branch's latest migration (no timestamp collision, no edit to an already-applied migration).
- Large tables: no full-table rewrite or long lock in the same transaction as live traffic. Indexes on large tables are built `CONCURRENTLY` (outside a transaction); new `NOT NULL` columns get a default or a backfill in steps.
- Destructive changes (drop, rename, type change) are split into expand and contract steps, and the code that still reads the old shape is gone before the contract step.
- Rollback is stated: a down migration, or a written reason why forward-fix is the plan.

## Access

- Every table in an exposed schema has RLS enabled, with policies per operation that check ownership or scope, not only the role.
- `GRANT` and `REVOKE` for `anon`, `authenticated` and service roles match the intended access. New functions do not inherit `EXECUTE` for `PUBLIC` by accident.
- `SECURITY DEFINER` functions are justified, live in a non-exposed schema where possible, set `search_path`, and check the caller inside the body.
- Views that expose user data use `security_invoker`.
- `UPDATE` policies have both `USING` and `WITH CHECK`, so a user cannot move a row into someone else's scope; an `UPDATE` also needs a matching `SELECT` policy or it silently changes nothing.
- Authorization never reads user-editable claims (for example user metadata in the JWT); it reads server-controlled claims or tables.

## Correctness

- Triggers fire on exactly the columns and transitions intended; deferred triggers and their ordering are understood.
- Queue and job tables (pgmq, pg_cron) have a retention or archive path.
- Constraints and foreign keys enforce what the code assumes.

## Tests

- Policy tests: one allowed and one denied case per role and per operation the PR touches.
- The migration runs in CI against a fresh database and against a copy with representative data volume when the change touches a large table.
