---
name: pr-review
description: Reviews someone else's pull request on Azure DevOps or GitHub and returns ranked, evidence-backed findings. Routes the changed files to focused review lenses (cache and realtime, auth and session, personal data in logs, external integrations, dashboards and metrics, database) and to the vendored library skills. Use when the user shares a PR link or number, or says "review this PR", "revisa a PR", "code review".
---

# PR review

Review a pull request the way a senior engineer on the owning team would: against what the PR says it does, the spec and ADR it cites, and the rules of the stack it touches. Report findings; never approve, merge, vote or post comments unless the user asks.

This skill reviews **other people's** pull requests. To get your own branch reviewed before calling it ready, use `dev-kit:requesting-code-review`.

## 1. Load the pull request

Read the PR metadata, every iteration's changed-file list and the diff. Use the first that works:

| Host | Preferred | Fallback |
|---|---|---|
| Azure DevOps | `azure-devops` MCP (`repo_get_pull_request_by_id`, threads, changes) | `az repos pr show --id <id>` plus `git fetch origin pull/<id>/merge` or the REST API `_apis/git/repositories/<repo>/pullrequests/<id>/iterations/<n>/changes?api-version=7.1` |
| GitHub | `github` plugin tools | `gh pr view <id> --json ...` and `gh pr diff <id>` |

Collect: title, description, author, source and target branch, status, linked work items, existing review threads (do not repeat what reviewers already raised), pipeline result, and the changed-file list.

Work from a local checkout of the PR's source branch whenever possible, so you can read whole files, run the tests and follow call sites. A diff alone hides missing changes.

If the PR is already completed or abandoned, say so first: findings then become follow-up work items, not merge blockers.

## 2. Build the review context

1. **Project rules.** Read the repository's `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING*`, and the PR template (`.azuredevops/pull_request_template.md` or `.github/pull_request_template.md`). They override this skill.
2. **Intent.** Open every spec, ADR or runbook the PR description cites (`docs/specs/`, `docs/architecture/decisions/`). The main question of the review is whether the code does what those documents say, and nothing they exclude.
3. **Owning system.** With the Compass MCP, find the system that owns the repository (`query_systems`), its tier, compliance tags (for example `LGPD`) and whether it handles personal data. A tier-1 system with personal data raises the bar for lenses C and D.
4. **Library versions.** Read the versions of the main libraries from the manifest. Library guidance must match those versions (Context7, or skills shipped in `node_modules`, see step 3).

## 3. Route the change to lenses

Classify each changed file once, then open only the lenses and skills that apply. Most PRs need two to four.

| Signal in the diff | Lens (in `references/`) | Library skills to load |
|---|---|---|
| Query keys, `useQuery`/`useMutation`, `invalidateQueries`, `setQueryData`, `staleTime`, prefetch, realtime or websocket channels, polling, `refetchOnWindowFocus` | **A. Cache and realtime** (`lens-cache-realtime.md`) | `dev-kit:tanstack-query-best-practices`, `dev-kit:tanstack-integration-best-practices` |
| Sign-in, session, cookies, token renewal, `acting user`, role or scope checks, server functions that read data for a user, middleware | **B. Auth, session and data scope** (`lens-auth-session.md`) | Official TanStack Start skills (below) |
| Any new or changed log line, error report, metric label, analytics event, or error message shown to users | **C. Personal data in logs** (`lens-personal-data-logging.md`) | none |
| HTTP clients, webhooks, queues, workers, calls to other systems, timeouts, retries | **D. External integrations** (`lens-integrations.md`) | none |
| Dashboards, KPIs, aggregations, charts, period filters | **E. Dashboards and metrics** (`lens-dashboards-metrics.md`) | `dataviz` if available, for chart form and color |
| SQL migrations, schema files, RLS policies, grants, database functions, triggers, indexes, queue tables | **F. Database** (`lens-database.md`) | `dev-kit:supabase-postgres-best-practices` |
| React components and hooks (any PR touching `.tsx`) | General React pass | `dev-kit:vercel-react-best-practices` (re-render, waterfall and bundle rules; skip Next.js-only rules) |
| TanStack Start server functions, routes, loaders, search params | General framework pass | Official TanStack skills in `node_modules/@tanstack/start-client-core/skills/` and `node_modules/@tanstack/router-core/skills/` |

**Official TanStack skills** ship inside the npm packages and match the installed version exactly. After `npm install` (or `pnpm install`) in the PR checkout, read `skills/<area>/SKILL.md` from those packages. Prefer them over any vendored or remembered TanStack guidance. If `node_modules` is not available, use Context7 for that version instead.

## 4. Review

**Small PRs (under ~30 changed files):** review in one pass, lens by lens.

**Large PRs:** split by layer (model and pure logic, server and data access, queries and cache, UI, tests) and review each layer separately. When subagents are available, give each layer to one reviewer with: the PR intent, the cited spec sections, the file list for that layer, and the lens files that apply. Each returns findings with file and line. Then deduplicate and check cross-layer issues yourself (a server change without the matching cache invalidation, a new field the UI never reads).

For every lens, also check:

- **Tests prove the claim.** Each behavior the description promises has a test that would fail without the change. Look for skipped, `.only`, `fixme` or weakened assertions, and for mocks of the very thing the change is about.
- **Out of scope stays out.** Items the PR or spec marks as excluded are not half-implemented.
- **Validation evidence.** The description shows what was run and where (environment, version). The pipeline for the PR's latest iteration passed.

## 5. Verify every finding

Before reporting, re-open the code for each finding and confirm it. Drop anything you cannot point to in the diff or in the files it calls. For each kept finding, write a concrete failure scenario (input or state, then the wrong result). Where a quick test or command can prove it, run it.

## 6. Report

Rank findings:

- **Blocker:** wrong behavior, data exposure, personal data in logs, missing authorization, data loss, broken migration.
- **Should fix:** a real bug with limited reach, missing test for a promised behavior, spec drift.
- **Nit:** naming, readability. Keep these few.

For each: file and line, what is wrong, the failure scenario, and the fix. Start the report with one line on what the PR does and whether it matches its spec, and end with what you could not verify (tests not run, environment not reachable).

Write the report in the user's language. If the user asks you to post it, post one summary thread plus inline threads only for blockers and should-fix items, and show the text before posting.
