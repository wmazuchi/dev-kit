---
status: accepted
date: 2026-12-18
deciders: [wmazuchi]
---

# Pull request review skills

## Context and Problem Statement

I review teammates' pull requests on Azure DevOps for a TanStack Start and Postgres product. The kit's `requesting-code-review` skill reviews my own branch before I call it ready; nothing in the kit reviews someone else's PR, and the Compass skill catalog has no review skill either.

A sample of four recent pull requests on that product showed the same review themes: TanStack Query cache and realtime list patching, session and token renewal, external HTTP integrations (TypeScript and Python workers), personal data kept out of logs (the owning system is tier 1 and tagged LGPD), dashboard metrics, and, in other PRs, Postgres migrations with RLS and grants.

Public agent skills now cover the library side of these themes. None of them knows the Compass policy, the review flow on Azure DevOps, or the personal-data rules.

## Decision Outcome

Add one orchestrating skill written here, `pr-review`, with six review lenses in `references/`. It loads library skills only when the changed files call for them.

| Component | Role in the kit | Compass Tech Radar status (2026-12-18) | Data leaving the machine | Decision |
|---|---|---|---|---|
| `pr-review` skill (this repository) | Loads the PR (Azure DevOps or GitHub), builds context from the repo's rules, cited specs and the owning Compass system, routes files to lenses, verifies and ranks findings | Uses listed tools only (Compass MCP, Azure DevOps, GitHub plugin) | PR data stays with the configured Azure DevOps or GitHub tools | Adopt |
| `tanstack-query-best-practices`, `tanstack-integration-best-practices` (DeckardGer/tanstack-agent-skills, MIT) | Query key, cache, invalidation, mutation, prefetch rules; Query with Router and Start | TanStack Query and Router: radar default for internal React apps. TanStack Start: controlled trial (ADR 0016) | None (prompt-only) | Vendor with patches. Community skill: there is no official TanStack Query skill yet; replace it when one ships |
| Official TanStack Start and Router skills | Server functions, execution model, middleware, auth primitives, search params | As above | None | Do not vendor. Read from the reviewed project's `node_modules`, so guidance matches the installed version |
| `supabase-postgres-best-practices` (supabase/agent-skills, MIT) | Postgres query, schema, RLS, locking and migration rules | Postgres is the adopted database; the Supabase CLI is listed as migration runner | None | Vendor. Applies to any Postgres |
| `supabase` platform skill (supabase/agent-skills) | Supabase platform: MCP, Edge Functions, Data API, dashboard | Supabase platform not adopted (the CLI points at CNPG); Supabase Studio demoted | Would direct the agent to Supabase-hosted docs and MCP | Reject. Its RLS and grants checklist is folded into the database lens |
| `vercel-react-best-practices` (vercel-labs/agent-skills, MIT) | React re-render, waterfall and bundle rules | React: radar default. Next.js App Router and RSC: not on the adopted path | None | Vendor with a scope patch: Next.js-only rules do not apply to TanStack Start projects |

Every vendored skill was read in full before adding it: no scripts, no instructions to fetch or run remote code, no hidden content. Upstream commits and patches are recorded in `plugins/dev-kit/UPSTREAM.md`.

## Considered and rejected

- **Community Azure DevOps PR review skills** (for example `azure-devops-pr-review`, Azure DevOps PR Agent). They overlap the method in `pr-review`, some depend on a marketplace-hosted MCP, and none applies the Compass policy. Their useful ideas (read existing threads first, review against exact source and target commits, post only approved comments) are in `pr-review`.
- **Generic code review skills** (for example `code-review-and-quality`). Overlap `requesting-code-review`; not worth a second general method.
- **Installing the upstream skill packs as plugin dependencies.** They live in other marketplaces, which would need `allowCrossMarketplaceDependenciesOn` entries and would pull every skill in each pack, including the rejected ones.
- **Separate top-level skills per lens.** Six more always-listed skills would crowd skill selection; the lenses only make sense inside a review, so they are reference files of `pr-review`.

## Consequences

- Good: PR reviews follow one method, check spec drift and personal data in logs every time, and use version-matched TanStack guidance.
- Bad: three more vendored upstreams to keep current by hand, one of them a community project.
- Product-specific knowledge (repository paths, people, internal hosts) stays out of this public repository. The skill discovers it at run time from the reviewed repository and Compass.

## Follow-ups

- Propose a review skill for the Compass catalog based on `pr-review`, so the team gets it without this personal kit.
- Replace `tanstack-query-best-practices` with an official TanStack Query skill when one is published.
