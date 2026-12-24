---
name: events-add
description: Add IT events to the Estonia IT Events calendar. Use when adding events from URLs (Facebook, Eventbrite, Luma, etc.) with full extraction, location resolution, and duplicate checking.
---

# Events - Add Event Skill

Add new events to Igor's "Estonia IT Events" Google Calendar with full content extraction and location resolution.

## Prerequisites

**ALWAYS load environment variables first:**

Note: Use `set -a && source ... && set +a` instead of `export $(grep ... | xargs)` because some env vars contain paths with spaces.

```bash
export TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
set -a && source "$TALLINN_DEV_ROOT/.env" && set +a
```

The variables live in the repository root's `.env`. The default root is `~/Projects/tallinn-dev`;
set `TALLINN_DEV_ROOT` if the repository is elsewhere. This works the same from Claude Code and Codex,
whether the skill folders are linked into an agent's discovery directory or used from the repository.

Required env vars:

- `$GOOGLE_CALENDAR_ID` - Target calendar ID
- `$GOOGLE_PLACES_API_KEY` - Google Places API key

## Workflow

When a link to an event is provided:

### 0. Get Current Date/Year

**⚠️ CRITICAL: Always check the current date FIRST to avoid year errors!**

```bash
date +"%Y-%m-%d %H:%M:%S %Z"
```

Use this date as reference when parsing event dates. If an event shows "Feb 13" without a year, it means the NEXT occurrence of Feb 13 from TODAY.

### 1. Extract Full Content

Open it in the skills-kit browser (or use `web_fetch` as fallback) to get the full event
description. The browser is session `$PLAYWRIGHT_CLI_SESSION` when that is set, else `tallinn-dev`, whose persistent profile
keeps Igor's logins; reach it only through the repo's
`node_modules/skills-kit/src/browser.ts` and `node_modules/skills-kit/src/tab.ts`. Other chats may be using it, and plain playwright-cli commands act on
whichever tab is current, so read the page in a background tab of your own, under a tag no other
chat uses (like `add-<HHMM>`), and never touch tabs you didn't open:

```bash
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/node_modules/skills-kit/src/browser.ts" list
# only if that session isn't listed:
bun "$TALLINN_DEV_ROOT/node_modules/skills-kit/src/browser.ts" open about:blank --headed

TAB="$TALLINN_DEV_ROOT/node_modules/skills-kit/src/tab.ts"
bun "$TAB" open add-1830 "<event url>"
bun "$TAB" run add-1830 <<'JS'
async (p, env) => {
  return await p.locator('body').innerText();
}
JS
bun "$TAB" close add-1830
```

`p` is the tab's Playwright Page, and `run` prints what the function returns.

**⚠️ Mandatory for Facebook events:**

- ALWAYS click the "See more" button to expand the full text before extraction
- Facebook truncates descriptions by default

**Where the full text lives on other platforms:**

- **Fienta**: `#desc .rich-text` keeps the line breaks; cut it where the ticket widget starts
  ("Piletid" / "Tickets"). The JSON-LD `description` is flattened into one line.
- **Luma**: `description_mirror` (ProseMirror JSON) in the page's `__NEXT_DATA__`; `start_at` and
  `end_at` there are UTC.
- **Fienta series** (`fienta.com/s/<slug>`, "+ mitu hilisemat aega"): create one calendar entry per
  session, each with its own session URL. The series HTML has one JSON-LD Event block per session
  with startDate, endDate and url.

### 2. Strict Content Policy

- **DO NOT summarize** - use the complete original text
- **DO NOT translate** - preserve the original language
- **Keep all formatting** - preserve line breaks, emphasis, emojis, etc.
- **Stay under 8,192 characters.** Google Calendar cuts a longer description there and still reports
  success (on 2026-12-24 a 12,723-character text came back ending mid-sentence). Shorten such a text
  before inserting it: drop page clutter first, then bullet lists and break descriptions, keep the
  rest verbatim and end with a link to the full programme. Then check that the description Google
  returns is as long as the one you sent.

### 3. Resolve Location

If a venue name is provided, resolve it to a full address:

```bash
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/node_modules/skills-kit/src/places.ts" "Venue Name, City"
```

Use the `address` field from the result for the calendar event location.

### 4. Check for Duplicates

**Before creating the event**, check if it already exists in the calendar.

Fetch existing events for the date range:

```bash
# Fetch events for the specific date
# IMPORTANT: Use RFC3339 format with timezone, NOT date-only format
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/node_modules/skills-kit/src/gws.ts" calendar events list \
  --params "$(jq -n --arg cal "$GOOGLE_CALENDAR_ID" '{calendarId: $cal,
    timeMin: "YYYY-MM-DDT00:00:00+02:00", timeMax: "YYYY-MM-DDT23:59:59+02:00",
    singleEvents: true, orderBy: "startTime"}')"
```

The events are in the output's `items`. **Note:** Date-only format (`YYYY-MM-DD`) does NOT work: it fails with `400 Bad Request`. Always use RFC3339 with timezone.

**Compare by:**

- Start time matches (within a few minutes tolerance)
- Event name matches (exact or very similar)

**If duplicate found:**

- ✅ Report: "Event already exists: [name] on [date]"
- ⛔ Do NOT create the calendar entry
- ✅ Stop workflow

**If no duplicate:**

- ✅ Proceed to step 5

### 5. Create Calendar Entry

Use `gws calendar +insert` with these requirements:

**Target Calendar:** MUST use `$GOOGLE_CALENDAR_ID`

**Description Format (MANDATORY):**

```
<EVENT_URL>

<FULL_EVENT_DESCRIPTION>
```

The first line MUST be the event URL, followed by an empty line, then the full description.

### 6. Command Template

```bash
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/node_modules/skills-kit/src/gws.ts" calendar +insert \
  --calendar "$GOOGLE_CALENDAR_ID" \
  --summary "Event Title" \
  --start "YYYY-MM-DDTHH:MM:SS+02:00" \
  --end "YYYY-MM-DDTHH:MM:SS+02:00" \
  --location "Full resolved address" \
  --description "https://event-url.com

Full event description text here..."
```

It prints the new event as JSON. Add `--dry-run` to see the request without creating anything.

**⚠️ Date format also applies to `+insert`:** `--start` and `--end` MUST use RFC3339 with timezone (e.g. `2027-03-01T09:00:00+02:00`). Date-only format (`2027-03-01`) is sent as a time and fails with `400 Bad Request`. For all-day or multi-day events, pick reasonable start/end times (e.g. `09:00:00` to `18:00:00` on the appropriate days).

**⚠️ The `+02:00` in these templates is winter time.** Estonia is UTC+3 from the last Sunday of
March to the last Sunday of October. Use the offset of the event's own date: in 2026,
`2026-10-19T17:30:00+03:00` but `2026-10-27T18:00:00+02:00`. A wrong offset puts the event an hour
off. Convert UTC sources (Luma) with the same rule.

## Quality Checklist

Before creating the event:

- ✅ **Checked current date/year FIRST** (run `date` command)
- ✅ Environment variables sourced
- ✅ Full content extracted (no truncation)
- ✅ Original language preserved (no translation)
- ✅ Location resolved via skills-kit's `places.ts` (if venue provided)
- ✅ Checked for duplicates in calendar (by date + name)
- ✅ No duplicate found (if duplicate exists, STOP)
- ✅ Description starts with URL on first line
- ✅ Empty line after URL
- ✅ Using correct calendar ID from env var
- ✅ **Verified year is correct in all date fields**

## Common Pitfalls

❌ **NOT CHECKING CURRENT DATE FIRST**: always run `date` first to avoid year errors!
❌ Not checking for duplicates before adding
❌ Using date-only format (YYYY-MM-DD) in the duplicate check: fails with 400 Bad Request!
❌ Using date-only format (YYYY-MM-DD) in `gws calendar +insert --start/--end`: fails with 400 Bad Request!
❌ Forgetting to click "See more" on Facebook
❌ Summarizing or shortening the description
❌ Translating the content
❌ Not resolving the venue to a full address
❌ Wrong description format (URL not on first line)
❌ Hardcoding calendar ID instead of using env var
