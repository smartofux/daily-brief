---
name: daily-brief
description: Write today's Daily Brief from the user's connected apps and publish it to their Daily Brief page. Use for /daily-brief:run, the scheduled morning run, or when the user asks to refresh, rerun or fix their daily brief.
---

# Daily Brief

The Daily Brief is a Claude artifact page (`assets/brief.html` in this plugin) that only displays data. Claude does all the reading and writing:
each run reads the user's connected apps, writes one JSON document to the artifact's database, and the open page updates by itself.

Settings live in `~/.claude/daily-brief/config.json`, written by `/daily-brief:setup`:

```json
{ "slug": "<artifact uuid>", "url": "https://claude.ai/...", "owner": "Ekene Joseph", "signoff": "Ekene", "heroQuery": "city skyline at night", "heroCount": 6, "time": "06:00" }
```

If that file is missing, stop and tell the user to run `/daily-brief:setup` first.

## Steps for one run

1. **Read settings.** Load the config file. Use `get_artifact` with the slug to confirm the page still exists (if it was deleted, tell the user to rerun setup).
2. **Find the connected apps.** Look at which connector tools this session has (Gmail, Google Calendar, Google Drive, Notion, Figma, Slack, GitHub, Linear and so on). That list fills `sources` and `apps`. Add these well-known apps to `apps` as `connected: false` if they're missing: Slack, GitHub, Unsplash.
3. **Gather from the last 24 hours** (since the previous brief's `generatedAt`, if there is one), read-only:
   - Gmail: unread or unanswered threads, sent proposals and invoices with no reply, new leads.
   - Calendar: today's events and anything without an agenda.
   - Notion and Drive: documents edited overnight, open tasks assigned to the user.
   - Figma: unresolved comments that mention or reply to the user.
   - Slack, GitHub and others when connected: direct mentions, review requests, assigned issues.
   Count roughly how many items you looked at, for `itemCount`. If a source fails after 2 tries, add its name to `failedSources` and carry on.
4. **Decide what matters.**
   - `todos`: the **3** things that most need the user today, ranked. Each one says why it matters (amount, date, who is waiting) in one or two plain sentences, and links to the source item.
   - `push`: the single biggest item Claude can move forward. Prefer follow-ups that Claude can draft. Give `drafts` with `to`, `subject`, `body` and `replyToMessageId` when replying in a thread. Write the drafts in the user's own voice from their sent emails, short and specific, signed with `signoff`. If nothing fits, set `push` to `null`.
   - `updates`: new information that needs no action, each with a one-word `tag`.
   - `caption`: one sentence about the shape of the day ("Two calls this afternoon, the morning is yours.").
   Never invent facts, names or amounts. Every item needs a real source and an `https://` url to it.
5. **Hero photos** (optional). If the Unsplash connector is connected, search it with `heroQuery` (vary it by weather or season if you like) and choose `heroCount` landscape photos. Download each one in its regular size with `curl -fsSL -o` into a new, empty folder in the scratchpad, then send them all with `upload_asset` (names `hero-0.jpg`, `hero-1.jpg`, …). Use the returned `/_blob/` urls as `hero[].src`, and the photographer's name and Unsplash profile url as `credit` and `creditUrl`. Then `list_assets` and `delete_asset` any hero photos that are more than 2 days old. Without Unsplash, leave `hero` as `[]`; the page shows its blue spark instead. The page can't load remote images, so never put an Unsplash url in `src`.
6. **Write the brief.** Read `briefs/today` with `db_get`. If it exists and its `date` is not today, first copy it to `briefs/yesterday`. Then `db_write` a `set` on `briefs/today` with the document below. Pass `ifVersion` for documents that already exist. Never write under `state/`, because that belongs to the page (to-dos ticked, panel hidden).
7. **On failure.** If the run can't finish, still write `briefs/today` with `status: "error"`, today's `date` and a one-sentence `error` the user can act on ("Gmail timed out after 3 tries."). The page shows it with a way to retry.
8. **Report** in two lines, because this final message becomes the user's notification on scheduled runs: "Your <Day> Brief is ready: <page url>", then "First up: <top to-do title>".

## The document (`briefs/today`)

```json
{
  "date": "YYYY-MM-DD (local)",
  "generatedAt": "ISO 8601 with offset",
  "status": "ok | error",
  "error": "only when status is error",
  "owner": "name shown in the nav",
  "caption": "one sentence",
  "itemCount": 87,
  "sources": ["Gmail", "Google Calendar"],
  "failedSources": [],
  "hero": [{ "src": "/_blob/...", "alt": "", "credit": "", "creditUrl": "https://unsplash.com/@..." }],
  "push": { "title": "", "body": "", "drafts": [{ "label": "", "to": [""], "subject": "", "body": "", "replyToMessageId": "optional" }] },
  "todos": [{ "id": "t1", "title": "", "body": "", "source": "Gmail", "url": "https://..." }],
  "updates": [{ "id": "u1", "title": "", "tag": "", "body": "", "source": "Notion", "url": "https://..." }],
  "apps": [{ "name": "Gmail", "connected": true }]
}
```

`assets/sample-brief.json` in this plugin is a full example. Keep text plain: the page escapes everything and shows no HTML or markdown.

## Rules

- Read-only on every app. The only write is to the brief's database (and the hero photos). Drafts are created later by the page itself, only when the user taps **Let's do it** and confirms.
- Never send, reply, label, archive or delete anything.
- Leave out anything that looks private or sensitive to others (health, HR, personal finances of other people) unless it's directly the user's own task.
