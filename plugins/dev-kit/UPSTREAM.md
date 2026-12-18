# Vendored skills

## obra/superpowers

The skills below are a curated subset of [obra/superpowers](https://github.com/obra/superpowers) (MIT, see `LICENSE-superpowers`). The Compass Tech Radar adopts Superpowers selectively: curate each skill, never import the whole collection.

- Upstream commit: `8ca22dba9a94f28898bbce59f2537ff4d87c747d` (2026-09-25, plugin version 6.4.2)
- Vendored: `brainstorming`, `test-driven-development`, `systematic-debugging`, `requesting-code-review`
- "Brownfield safety" from the radar's core list has no matching upstream skill. It is covered by rule 1 in `rules/workflow.md`.

### Local patches

| Skill | Change | Reason |
|---|---|---|
| brainstorming | Removed the visual companion (local browser server, scripts) | Smaller surface; not part of the curated core |
| brainstorming | Hand-off goes to "write the implementation plan" (Compass `agentic-coding-workflow`) instead of the non-vendored `writing-plans` skill | Only curated skills ship |
| brainstorming | Specs saved to `docs/specs/`, committed on a branch, in English | Compass repository shape and language rule |
| brainstorming | Removed the optional `elements-of-style` reference | Not vendored |
| test-driven-development | Added the "Ituran evidence bar" section | Compass `system-foundation` testing policy |
| test-driven-development | Dropped the `writing-skills` cross-reference | Not vendored |
| systematic-debugging | References point to `dev-kit:test-driven-development` and the completion checklist | Non-vendored skills removed |
| systematic-debugging | Removed upstream test/creation-log files | Upstream development artifacts |
| requesting-code-review | Example plan path set to `docs/specs/` | Compass repository shape |

### Updating from upstream

Review upstream changes as diffs, never as a blind overwrite. Re-apply the patches above, bump `version` in `.claude-plugin/plugin.json`, and record the new upstream commit here.

## Library review skills (used by `pr-review`)

Added in plugin version 2.2.0. See ADR 0003. All are MIT. Each is copied as-is except for the patches listed.

| Skill (dev-kit name) | Upstream path | Upstream commit | License |
|---|---|---|---|
| `supabase-postgres-best-practices` | [supabase/agent-skills](https://github.com/supabase/agent-skills) `skills/supabase-postgres-best-practices` | `c9be0e931b7930f7d02126d04774d904c381e7d7` (2026-10-02) | MIT, `LICENSE-supabase-agent-skills` |
| `vercel-react-best-practices` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) `skills/react-best-practices` | `18e8440f8e9eebe072fe1617bf19af957e942a97` (2026-12-11) | MIT (declared in the skill's frontmatter; the upstream repository has no LICENSE file) |
| `tanstack-query-best-practices` | [DeckardGer/tanstack-agent-skills](https://github.com/DeckardGer/tanstack-agent-skills) `skills/tanstack-query` | `b2fc14c974b2ca09b38de09c28237f240175205b` (2026-09-09) | MIT, `LICENSE-tanstack-agent-skills` |
| `tanstack-integration-best-practices` | same repository, `skills/tanstack-integration` | same commit | same |

Not vendored on purpose:

- **Official TanStack Start and Router skills.** They ship inside `@tanstack/start-client-core` and `@tanstack/router-core` (`skills/`), matched to the installed version. `pr-review` reads them from the reviewed project's `node_modules`.
- **`supabase` (platform skill) from supabase/agent-skills.** The Compass radar uses the Supabase CLI only as a migration runner over CNPG and does not adopt the Supabase platform; its RLS and grants checklist is folded into `pr-review/references/lens-database.md`.
- **Community TanStack Start and Router skills** from DeckardGer/tanstack-agent-skills: superseded by the official ones above.

### Local patches

| Skill | Change | Reason |
|---|---|---|
| supabase-postgres-best-practices | Removed `CHANGELOG.md` | Upstream release artifact |
| vercel-react-best-practices | Directory renamed from `react-best-practices` to match the skill name | Skill name and folder must match |
| vercel-react-best-practices | Kept `SKILL.md` and `rules/`; removed `REFERENCE.md` (compiled duplicate of `rules/`), `README.md`, `metadata.json` | Smaller surface, no duplicated rules |
| vercel-react-best-practices | Replaced "Full Compiled Document" with "Scope in dev-kit": Next.js-only rules do not apply on TanStack Start | Compass radar: TanStack Start, no RSC |
| tanstack-query-best-practices, tanstack-integration-best-practices | Directory renamed to match the skill name | Skill name and folder must match |

### Updating

Same as Superpowers: review upstream diffs, re-apply the patches, bump the plugin version, and record the new commit here.
