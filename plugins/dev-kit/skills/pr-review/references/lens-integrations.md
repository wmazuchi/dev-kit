# Lens D: external integrations

Applies to HTTP clients, workers, queues, webhooks and calls to other internal systems or vendors, in any language.

## Each outbound call

- Has an explicit timeout sized to the user-facing budget. A call made while a person waits on screen gets seconds, not the library default.
- Validates its input before calling. If the call cannot succeed (missing or malformed ID, wrong format), skip it and record why instead of sending a request that is sure to be rejected.
- Uses the right credential: the acting user's token when the other system must apply that user's permissions, a service credential only when the PR says why.
- Maps responses deliberately: 2xx success, 4xx a caller or data problem (do not retry), 5xx and timeouts transient (retry with backoff and a cap), and anything unexpected logged without the body (lens C).

## Retries and idempotency

- Retries are bounded and use backoff with jitter. No retry inside a retry (client plus worker plus queue).
- Calls that create or change data are idempotent (idempotency key, upsert, or a check before writing) or are not retried automatically.
- Workers and queue consumers tolerate the same message twice and messages out of order; poison messages go to a dead-letter path instead of blocking the queue.

## Flow and latency

- Sequential calls that do not depend on each other run in parallel.
- A workflow step that only reads (for example an address or postal-code lookup) should not go through a write or orchestration path that adds seconds.
- Timing logs, when added, cover each hop so the slow one can be found later.

## Contracts

- Field names, types and required fields match the other system's contract; a change on our side that the other side must also make is called out in the description.
- Tests cover success, a 4xx, a 5xx or timeout, and the skip path, with the other system mocked at the HTTP boundary (not the client class under test).
