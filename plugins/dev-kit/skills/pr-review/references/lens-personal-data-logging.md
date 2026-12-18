# Lens C: personal data in logs

Applies to every new or changed log line, error report, trace attribute, metric label and analytics event. For systems tagged LGPD (or GDPR) in Compass, a finding here is a blocker.

## Never log

- Names, CPF or other national IDs, phone numbers, email addresses, street addresses, license plates, vehicle IDs tied to a person, free-text messages from customers, payment data.
- Request or response bodies from other systems. They often echo the customer's data back (for example a validation error that repeats the name and address it rejected).
- Tokens, cookies, authorization headers, session IDs, API keys, or URLs whose query string carries any of these.
- Full exception objects from HTTP clients: many include the request config with headers and body.

## Prefer

- Fixed message text plus structured, non-personal fields: internal record IDs (UUIDs), status codes, durations, counts, step names, and the **names** of rejected fields, not their values.
- One log per phase that can fail, including the failing phase, so the timeline is complete without personal data.
- Rate limiting or aggregation for logs that can repeat per request or per heartbeat.

## Check

- Search the diff for log calls (`console.`, `logger.`, `log.`, `logging.`, `print(`, `captureException`, `span.setAttribute`) and read every argument.
- Check what the logged object contains at runtime, not just its variable name.
- Error messages shown to users do not reveal another customer's data or internal identifiers.
- Tests assert that a known personal value does not appear in the captured log output for the failure paths the PR adds.
