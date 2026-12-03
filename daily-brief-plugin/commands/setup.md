---
description: Set up your Daily Brief page and its morning schedule
---

Set up the Daily Brief for this user. Do each step in order and tell them briefly what you did.

1. **Ask** in one question card (the AskUserQuestion tool; the user can always type their own answer under "Other"). If `~/.claude/daily-brief/config.json` already exists, first offer to keep its answers and its page.
   - **Time:** when the brief should be ready. Options: 06:00, 07:00, 08:00 (they can type any other time).
   - **Days:** Every day, Weekdays (Mon–Fri), Weekends only, or Custom (they type the days, such as "Mon, Wed, Fri").
   - **Name:** the name at the top of the page, and how to sign follow-up drafts.
   - **Photo theme** for the hourly hero: City skyline at night, Nature at dawn, Abstract blue light, or their own.

2. **Publish the page.** Read `${CLAUDE_PLUGIN_ROOT}/assets/brief.html` in full, then publish with `publish_files`, title "Your Daily Brief", icon "sun", with these files (`path` is under `${CLAUDE_PLUGIN_ROOT}/assets/`):
   - `brief.html` as `index.html`
   - `brand/og-image.png`, `brand/favicon.svg`, `brand/favicon.ico` and `brand/apple-touch-icon.png`, each as the same path (for example `brand/og-image.png`)

   The share image becomes the page's link preview. If reusing an existing page, republish to its slug with its live version and the same files.

3. **Declare what the page may do**, with `declare_capabilities` on the new slug (after publishing):

   ```json
   {
     "db": { "rules": [
       { "path": "briefs", "read": "owner", "write": "owner" },
       { "path": "state",  "read": "owner", "write": "owner" }
     ] },
     "user": {},
     "assets": {},
     "mcp": { "servers": [ { "server": "Gmail", "tools": ["create_draft"] } ] },
     "desktop": {}
   }
   ```

   Reading is owner-only, so if they share the page by link, visitors see a sample and an install card, never their brief. The page uses `mcp` only to create Gmail drafts after the user confirms, never to send. `desktop` lets them install the page as its own app from the **Install as app** button in its footer, with the blue S icon, a Dock count of open to-dos and, if they allow it, a notification when the brief is ready.

4. **Save settings** to `~/.claude/daily-brief/config.json`: `slug`, `url`, `owner`, `signoff`, `heroQuery`, `heroCount` (6), `time` ("07:00"), `days` ("every day", "weekdays", "weekends" or a list like ["mon","wed","fri"]).

5. **Schedule it** with `create_scheduled_task`: taskId `daily-brief`, title "Daily Brief", a cron that starts 15 minutes before their chosen time on their chosen days, in local time (07:00 every day → `45 6 * * *`; weekdays → `45 6 * * 1-5`; weekends → `45 6 * * 0,6`; Mon, Wed, Fri → `45 6 * * 1,3,5`). Use this prompt:

   > Run the daily-brief skill from the daily-brief plugin: read ~/.claude/daily-brief/config.json, gather the last 24 hours from my connected apps (read-only), and write today's brief to my Daily Brief artifact. Follow the skill's steps and rules exactly.

   Save the returned `taskId` in the config. Tell them it runs while the Claude app is open and the computer is awake; if it's closed at that time, it runs the next time the app opens. The app shows a notification when each run finishes (if Claude's notifications are on), and they can change the time or days any time with `/daily-brief:schedule` (for example `/daily-brief:schedule 07:30 weekdays`, or `pause`).

6. **Check the connectors.** List which useful apps are connected now and which aren't (Slack, GitHub, Unsplash for the hourly photos). Point them to https://claude.ai/settings/connectors to add more.

7. **First brief.** Offer to run `/daily-brief:run` now so the page isn't empty. Finish with the page link, and mention they can install it as an app from the button at the bottom of the page (Claude desktop app only).
