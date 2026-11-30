# Monitor this project

Scopes: `monitor.write`, `heartbeat.write` (reading existing monitors needs `monitor.read`, reading alert channels `notification_channel.read`).

## 1. Read the repository

Collect, and show the user what you found and where:

- Production URL (README, deploy config, `package.json` homepage, hosting settings). Ask if unsure; never guess a domain.
- A health route (`/health`, `/api/health`, `/healthz`) if the code has one; otherwise the home page.
- A few important public routes (login page, pricing, main API route). Fewer is better: every check costs.
- Scheduled jobs: `vercel.json` `crons`, GitHub workflow `on.schedule`, Supabase cron (`pg_cron`, scheduled functions), `node-cron`/`cron` packages, Kubernetes CronJobs, crontab files.

## 2. Existing state

`GET /v1/monitors?limit=250` and `GET /v1/heartbeats`: note monitors that already watch the same URL.

`GET /v1/notification_channels`: who should hear about an outage. New monitors alert only the channels you pass; without one, nobody is told. Suggest the email channel of the user's own address (the app preselects it) and ask before using others.

## 3. Dry run

`POST /v1/monitors/batch/dry-run` with the same body you will later send (1 to 500 rows):

```json
{
  "defaults": {"interval_seconds": 300, "regions": ["eu"], "http_method": "GET", "recovery_period": 60},
  "notification_channel_ids": ["<the chosen channel id>"],
  "default_alert_plan": true,
  "create_paused": false,
  "rows": [
    {"line": 1, "fields": {"name": "Shop home", "url": "https://shop.example.com/"}},
    {"line": 2, "fields": {"name": "Shop health", "url": "https://shop.example.com/api/health"}}
  ]
}
```

The response has `dry_run_id`, `rows[]` with `status` (`ready`, duplicate, error), `errors` and `warnings` per row, a `summary` (`total`, `ready`, `duplicates`, `errors`, `warnings`) and `capacity` (`current`, `limit`). Duplicates are skipped unless a row sets `allow_duplicate: true`; do not set it without asking. Fix errors before going on.

The API does not return a cost estimate. Estimate the monthly extra usage yourself: executions per month = 30 x 86400 / interval_seconds x number of regions, per monitor; sum over the new monitors, then multiply with the check price on https://upfour.io/pricing. Say it is an estimate. Every check type costs the same; a monitor on a 60-second interval costs five times one on 300 seconds.

`default_alert_plan: true` adds the reminder plan "Just me" (an email every 15 minutes for up to 2 hours) when one of the channels is the key owner's own email channel. `http_method` and `recovery_period` match the app's forms; without them the import checks with HEAD and counts a monitor as recovered after the first good check.

Show the user: monitors to create, who is alerted, duplicates that are skipped, warnings, the estimate. Wait for agreement.

## 4. Create

`POST /v1/monitors/batch` with the identical body plus `"dry_run_id": "<from the dry run>"` and a fresh `Idempotency-Key`. A row error returns 422 and creates nothing; a changed body or changed state returns 409, run the dry run again. Success is 201.

Scheduled jobs, one request each, `POST /v1/heartbeats`:

```json
{"name": "nightly report", "expected_interval_seconds": 86400, "grace_period_seconds": 3600}
```

Interval is the schedule, grace is the allowed lateness. The response contains `slug` and `ping_url`. The deadline starts at the first check-in, so a job that never pinged never alerts: run the job once after adding the ping.

## 5. Add the check-in to the job

A successful run requests `GET https://app.upfour.io/v1/heartbeat/<slug>`. Ping only after the work succeeded, so a failing job stays silent and upfour alerts. Shell example:

```bash
curl -fsS --max-time 10 --retry 3 https://app.upfour.io/v1/heartbeat/<slug>
```

In Node, `await fetch(url)` as the last statement of the job. Keep the slug in an environment variable or config, not hard-coded across files. Show the diff; do not commit or deploy. More: https://upfour.io/docs/api/recipes/backup-heartbeat
