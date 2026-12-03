---
description: Change what time your Daily Brief is ready, or pause it
argument-hint: "[07:30] [every day | weekdays | weekends | mon,wed,fri] [pause | resume]"
---

Change the Daily Brief's morning schedule.

1. Read `~/.claude/daily-brief/config.json`. If it's missing, tell the user to run `/daily-brief:setup` first and stop.
2. Work out what they want from `$ARGUMENTS` (a time, days, or both, or pause/resume). If it's empty, show the current time and days from the config, then ask in one question card: the time (06:00, 07:00, 08:00 or their own) and the days (Every day, Weekdays, Weekends, or Custom), plus a Pause option. Keep whichever of time or days they didn't change.
3. Find the scheduled task with `list_scheduled_tasks` (taskId `daily-brief`, or the `taskId` saved in the config).
   - **New time or days:** `update_scheduled_task` with a cron that starts 15 minutes before the time, on those days, in local time, so the brief is ready on time (07:00 every day → `45 6 * * *`; weekdays → `45 6 * * 1-5`; weekends → `45 6 * * 0,6`; Mon, Wed, Fri → `45 6 * * 1,3,5`). Save `time` and `days` to the config.
   - **Pause:** turn the task off with `update_scheduled_task` and save `"paused": true`. **Resume:** turn it back on and remove `paused`.
   - If the task is missing, create it as `/daily-brief:setup` step 5 describes.
4. Reply in one line with the new time and days, and remind them that the app shows a notification when the brief is ready if Claude's notifications are on.
