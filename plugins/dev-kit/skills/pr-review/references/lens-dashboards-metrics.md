# Lens E: dashboards and metrics

Applies to KPIs, aggregations, charts, rankings and period filters. If the `dataviz` skill is available, use it for chart form, color and accessibility.

## Numbers are right

- Each metric has one definition, written in the spec, and the code matches it: numerator, denominator, which statuses count, and how cancelled, transferred or reopened items are treated.
- Averages, medians and percentiles are computed over the right population, with empty sets shown as "no data", not 0 or NaN.
- Rates guard against division by zero; percentages and durations are rounded only for display.
- "Today", "7 days" and similar periods use the business time zone, not UTC or the browser's zone, and the boundaries are inclusive or exclusive on purpose. Daylight-saving and midnight boundaries are tested.
- Comparisons (versus yesterday, versus last week) compare equal spans, including partial days.
- Where the server aggregates, the client does not aggregate again over a truncated page of rows.

## Scope

- The selected team, queue and operator filters reach the query and are enforced on the server (lens B). A metric never mixes rows from scopes the user cannot see.
- Per-area variants (recipes, layouts) fall back to a defined default when an area has no variant, and the fallback is tested.

## Presentation

- Every block has loading, empty and error states, and a block's failure does not blank the whole page.
- Charts start at zero where length encodes value; units and periods are labeled; colors keep the same meaning across blocks.
- Filters live in typed search params, survive reload and produce shareable URLs.

## Performance and tests

- Queries read existing indexed columns or views; a dashboard does not fan out one query per block per refresh when one query can serve several blocks.
- Tests use fixed fixtures with hand-computed expected values for each metric, including edge cases (no rows, one row, period boundary).
