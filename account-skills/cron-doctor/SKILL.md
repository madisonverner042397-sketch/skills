---
name: "cron-doctor"
description: "Write, explain, validate and debug cron schedules: English to cron and back, next run times, timezone and DST traps, jobs that don't run. Covers Unix cron, GitHub Actions, Kubernetes, AWS and Quartz."
---

# Cron Doctor

## Field reference (standard 5-field)
```
┌ minute (0-59)
│ ┌ hour (0-23)
│ │ ┌ day of month (1-31)
│ │ │ ┌ month (1-12 or JAN-DEC)
│ │ │ │ ┌ day of week (0-6, Sun=0; 7=Sun on many systems; or SUN-SAT)
* * * * *
```
`*` any · `,` list · `-` range · `/` step (`*/15`). Some systems add a seconds field (Quartz, Spring: 6-7 fields) or support `L`, `W`, `#`, `?` (Quartz, AWS). Confirm which dialect before writing.

## Platform differences

| Platform | Fields | Timezone | Notes |
|---|---|---|---|
| Unix cron / cronie | 5 | System TZ, or `CRON_TZ=` per crontab on some implementations | `%` must be escaped in commands |
| GitHub Actions `schedule` | 5 | Always UTC | Can be delayed under load; minimum ~5 min; disabled after 60 days without repo activity on public repos |
| Kubernetes CronJob | 5 | Controller TZ unless `spec.timeZone` set | Set `concurrencyPolicy`, `startingDeadlineSeconds` |
| AWS EventBridge | 6 (`cron(m h dom mon dow yr)`) | UTC unless a scheduler TZ is set | One of dom/dow must be `?` |
| Quartz / Spring | 6-7 incl. seconds | App TZ | `?` required in dom or dow |

## Gotchas
- **Day-of-month AND day-of-week**: in standard cron, if both are restricted, the job runs when **either** matches (OR), not both. `0 9 1 * MON` runs on the 1st **and** every Monday.
- **Timezone**: GitHub Actions and many clouds use UTC. 9am in Halifax/Moncton is 12:00 or 13:00 UTC depending on DST.
- **DST**: jobs between 02:00 and 03:00 local can be skipped or run twice on change days. Schedule outside that window or use UTC.
- `*/7` in minutes resets each hour (runs at :00, :07 ... :56, then :00), not every 7 minutes continuously.
- `0 0 31 * *` skips months without a 31st. For "last day of month," use `L` where supported, or run daily and check in the script.
- Many jobs at `0 * * * *` cause load spikes; offset the minute.

## Translate and verify
Always list the next 5 run times to confirm intent:
```python
# pip croniter if available; otherwise compute by hand and say so
from croniter import croniter
from datetime import datetime
from zoneinfo import ZoneInfo
it = croniter("30 8 * * 1-5", datetime.now(ZoneInfo("America/Moncton")))
for _ in range(5): print(it.get_next(datetime))
```
Explain the expression in one plain sentence including the timezone ("8:30 am Monday to Friday, Moncton time").

## Debug a job that doesn't run
1. Is the scheduler running? (`systemctl status cron`, `kubectl get cronjob`, workflow enabled in Actions tab)
2. Is the expression what you think? List next run times.
3. Timezone mismatch? Compare scheduler TZ with the intended one.
4. Did it run but fail? Check logs: `grep CRON /var/log/syslog`, `journalctl -u cron`, job pod logs, Actions run history.
5. Environment: cron has a minimal `PATH` and no shell profile. Use absolute paths, set env vars in the crontab or script, `cd` explicitly.
6. Permissions and file ownership of the script; executable bit; correct shebang.
7. Unescaped `%` in the crontab command line.
8. Output: redirect to a log (`>> /var/log/job.log 2>&1`) so failures are visible.
9. Overlap: long jobs stacking; use `flock -n /tmp/job.lock cmd` or `concurrencyPolicy: Forbid`.

## Output
The expression, the plain-English reading with timezone, the next 5 run times, and any gotchas that apply.