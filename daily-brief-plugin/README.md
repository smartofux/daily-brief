# Your Daily Brief

Your morning, sorted from the apps you already use. A page that tells you what matters today, written by Claude from the apps you've already connected to it. There's nothing to log in to again: the page is only a view, and Claude does the reading.

## What you get

- **Push your work forward:** the one thing Claude can move for you, such as follow-up drafts for quiet proposals. They are created in Gmail only after you tap and confirm, and nothing is ever sent.
- **Top to-dos:** the three things that need you today, each with why and a link to the source. Tick them off on the page.
- **New updates:** what changed overnight that needs no action.
- **A photo that changes every hour** (with the Unsplash connector), plus your connected apps at a glance.
- **Its own app:** tap **Install as app** at the bottom of the page in the Claude desktop app. You get a window with your icon, a Dock count of open to-dos and, if you allow it, a notification when the brief is ready. It still runs on your Claude sign-in and connectors.

## Install

In Claude Code:

```bash
/plugin marketplace add smartofux/daily-brief
```

```bash
/plugin install daily-brief@smartofux
```

Then run:

```bash
/daily-brief:setup
```

Setup asks for your name, how to sign drafts, what time and which days you want the brief, and a photo theme. It then publishes your private page, schedules the morning run and gives you the link. Each morning, the Claude app notifies you when the brief is ready (if its notifications are on).

## Commands

| Command | What it does |
| --- | --- |
| `/daily-brief:setup` | Publishes your page, saves your settings and schedules the morning run |
| `/daily-brief:run` | Writes today's brief now |
| `/daily-brief:schedule` | Changes the time and days, e.g. `/daily-brief:schedule 07:30 weekdays` or `mon,wed,fri`. Also `pause` and `resume` |

## What it needs

- **Claude Code desktop app.** The morning run is a scheduled task, so it runs while the app is open and the computer is awake. If the app is closed, it runs the next time you open it.
- **Connectors** at [claude.ai/settings/connectors](https://claude.ai/settings/connectors). Gmail and Google Calendar are the core. Drive, Notion, Figma, Slack and GitHub make it richer. Add Unsplash for the hourly photos.

## How it works

```
scheduled task (each morning)
  └─ daily-brief skill: reads your connectors (read-only)
       ├─ uploads the hero photos to the page
       └─ writes briefs/today to the page's database
your Daily Brief page (a private Claude artifact)
  ├─ shows briefs/today, and updates live when it changes
  ├─ saves ticked to-dos and panel settings under state/
  └─ creates Gmail drafts only when you confirm
```

## Files

- `commands/`: the `setup` and `run` commands
- `skills/daily-brief/SKILL.md`: how each run gathers, ranks and writes the brief, including the data format
- `assets/brief.html`: the page. Open `brief.html#demo` in a browser to preview it with sample data. Add `&state=empty`, `error`, `partial`, `stale`, `clear`, `loading`, `offline`, `fail-drafts` or `fail-save` to preview each state.
- `assets/sample-brief.json`: a complete example brief
- `assets/brand/`: favicon (SVG, ICO and PNG sizes), home screen icons and the 1200 × 630 share image, exported from the Figma file

## Make it yours

The page uses the smartofux brand: Newsreader and Inter type, electric blue, and the script S mark. To rebrand, edit the colour variables at the top of `brief.html` and replace the `<symbol id="s">` logo path and the images in `assets/brand/`. The name in the nav comes from your setup answers.

## Privacy

Your page is private to you unless you share it, and even then only you can read your brief: anyone else who opens the link sees a sample and how to get their own. Briefs live in that page's database. Claude never sends, deletes or changes anything in your apps. The only thing the page can do there is create Gmail drafts after you confirm.
