# Lens A: cache and realtime

Load `dev-kit:tanstack-query-best-practices` and `dev-kit:tanstack-integration-best-practices` for the rules. This lens covers the failure modes that show up when server state, a client cache and a realtime feed all touch the same list.

## Keys and ownership

- Every query key comes from a key factory; no inline arrays that drift from the factory.
- The key includes every input of the query function (user, team, queue, period, filters, page). A missing input serves one user's or filter's data to another.
- Exactly one place owns each list. If two queries hold the same rows (a "mine" list and an "inbox" list), the PR states which one is patched and which is invalidated.

## Invalidate or patch

- `invalidateQueries` on every event refetches whole lists: check for refetch storms (realtime events, window focus, intervals all firing together).
- When the PR patches rows in place (`setQueryData`), check:
  - the patch applies to every cached variant of the list (all filter and page keys), or the others are invalidated;
  - insert, update, move-out and delete are all handled, including a row that leaves the list because a filter no longer matches;
  - sort order is recomputed after the patch with the same comparator the server uses, including the tie-breaker; otherwise rows jump on the next refetch;
  - the patch is idempotent: the same event delivered twice, or out of order, leaves the same result (compare versions or timestamps).
- A mutation either updates the cache from its response or invalidates the affected keys. Optimistic updates have a rollback.

## Freshness

- `staleTime` and `gcTime` are set on purpose; a global default change is called out in the description, with the screens it affects.
- `refetchOnWindowFocus`, `refetchInterval` and `refetchOnReconnect` are not stacked on top of a realtime feed for the same data without a reason.
- Prefetch on route or tab change does not refetch data that is already fresh in the cache.

## Realtime channel lifecycle

- Subscribe once per channel; leaving the screen or changing the filter unsubscribes. Look for duplicate subscriptions after re-render, rejoin or token renewal.
- Reconnect triggers one catch-up read, not a refetch of everything.
- Events for rows the user may not see are dropped on the client and, more importantly, never delivered by the server (see lens B).

## Rendering

- A cache patch re-renders only the changed rows: list items have stable keys, selectors (`select`) avoid new object identities, and large lists are not re-created on each event.
- Tests: a realtime event in a test updates the list without a network refetch; a render-count test exists when the PR claims fewer renders.
