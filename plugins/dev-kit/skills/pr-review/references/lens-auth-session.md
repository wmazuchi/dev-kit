# Lens B: auth, session and data scope

For TanStack Start, read the official `start-core` skills from `node_modules` (`auth-server-primitives`, `middleware`, `server-functions`, `execution-model`).

## Where code runs

- Code that reads secrets, tokens or other users' data runs only on the server (`createServerFn`, server routes, server-only modules). TanStack Start loaders run on both server and client; anything imported by a loader can reach the browser bundle.
- No secret, service key or long-lived token is returned to the client or serialized into route data.

## Identity on every call

- Each server function resolves the acting user from the request (session or token), never from an argument the client sends.
- Inputs are validated (schema, for example Zod) before use, including IDs, which are checked against what the acting user may access.
- Authorization is enforced at the data layer as well as in the UI: hiding a button is not access control. With PostgREST or Supabase, the query runs with the user's token so RLS applies; a service-role or admin client needs a written reason.

## Data scope

- Filters such as team, queue, tenant or region are checked on the server against the acting user's grants. A supervisor selector in the UI must not let the user pick a scope they do not own by editing the URL or search params.
- Each protected read has a denied-attempt test (another user's ID, another team's scope).

## Session lifecycle

- Token renewal, cookie refresh and tab or window coordination do not count as a new login or logout, and do not reset presence or state as a side effect.
- Concurrent renewals are deduplicated: several tabs or requests share one in-flight refresh instead of each calling the identity provider.
- A 401 triggers at most one refresh and one retry. Look for retry loops that turn one expired token into thousands of requests.
- Logout and session expiry clear cached user data (query cache, local drafts that contain personal data).

## Cookies

- `HttpOnly`, `Secure`, `SameSite` set deliberately; no session data in `localStorage`.
- State-changing requests are protected against CSRF (SameSite plus method checks, or a token).
