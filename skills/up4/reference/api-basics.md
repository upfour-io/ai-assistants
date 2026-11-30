# upfour API basics

Source of truth: https://upfour.io/api/openapi.json. Every route below is part of the public API.

## Request

```bash
curl -sS https://app.upfour.io/v1/monitors \
  -H "Authorization: Bearer $UP4_API_KEY"
```

POST bodies are JSON (`Content-Type: application/json`). Keys start with `pls_`; JWTs and session cookies do not work on the public API.

## Response

```json
{"data": [ ... ], "pagination": {"limit": 50, "has_more": true, "next_cursor": "..."}}
```

List routes take `limit` (default 50, at most 250). `GET /v1/monitors` also takes `cursor` (the previous `next_cursor`). Lists can be `null` when empty; guard for that.

## Errors

```json
{"error": {"code": "insufficient_scope", "message": "...", "request_id": "...", "details": {"required_scope": "monitor.write"}}}
```

Quote `code` and `request_id` when you report a problem. Common cases:

| Status | Code | Meaning |
|---|---|---|
| 401 | `unauthorized` | Key missing, wrong, revoked or expired |
| 403 | `insufficient_scope` | The key lacks the scope in `details.required_scope` |
| 403 | `read_only_api_key` | A read-only key was used on a write route |
| 404 | `not_found` | Wrong id, or not visible to this key |
| 409 | | Idempotency key reused with a different body, or a stale dry run |
| 429 | `rate_limit_exceeded` | Wait `Retry-After` seconds, then retry |

## Idempotency

Send `Idempotency-Key: <unique value>` on every `POST` that creates something. `POST /v1/monitors/batch` requires it. Same key and same body after a lost response returns the stored result (status 200 instead of 201); the same key with another body returns 409.

## Scopes used by this skill

| Scope | Allows |
|---|---|
| `monitor.read`, `heartbeat.read`, `incident.read` | Reading monitors, scheduled jobs, incidents |
| `monitor.write` | Create/change/pause monitors, batch import, check now |
| `heartbeat.write` | Create and change scheduled jobs |
| `incident.insight.write` | Add and remove assessments on an incident |

Do not request `monitor.delete` or `status_page.write`.

## Agency mode

Accounts that use clients can scope lists to one client; see https://upfour.io/docs/api/client-scope. Without it, ignore `client_id`.
