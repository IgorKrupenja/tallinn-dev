---
name: events-crawl
description: Crawl event sources from Vivaldi bookmarks to discover new IT events in Estonia. Opens each source in browser, extracts event candidates, presents them for approval, then adds approved ones to calendar and updates Coda.
---

# Events - Crawl Sources Skill

Discover new IT events by crawling bookmarked event sources. Extracts candidates, deduplicates against the calendar, and presents a batch for user approval.

## Prerequisites

**ALWAYS load environment variables first:**

Note: Use `set -a && source ... && set +a` instead of `export $(grep ... | xargs)` because some env vars contain paths with spaces.

```bash
export TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
set -a && source "$TALLINN_DEV_ROOT/.env" && set +a
```

The variables live in the repository root's `.env`. The default root is `~/Projects/tallinn-dev`;
set `TALLINN_DEV_ROOT` if the repository is elsewhere. This avoids relying on Claude's or Codex's
skill-discovery directory and uses the same configuration from either agent.

Required env vars:

- `$BOOKMARKS_FILE` - Path to Chromium bookmarks JSON file
- `$BOOKMARKS_FOLDER` - Folder path in bookmarks (e.g. `talllinn.dev/Sources`)
- `$GOOGLE_CALENDAR_ID` - Target calendar ID
- `$GOOGLE_PLACES_API_KEY` - Google Places API key
- `$CODA_API_TOKEN`, `$CODA_DOC_ID`, `$CODA_TABLE_ID` - Coda access

Also used: **`events-crawl/state.json`**, the memory of what Igor was offered and passed on, so
the same events are never offered twice. What is already *added* is not tracked there; the
calendar is the source of truth for that. It also remembers the newest issue read of each
newsletter source. See the **Candidate memory** section near the end of this file. If
`state.json` is missing, create it from `state.example.json`.

## Overview

1. Read event source URLs from Vivaldi bookmarks (fresh each time)
2. Open each source in browser and extract event links/info
3. Verify ALL sources were crawled (mandatory checkpoint)
4. Dump the calendar (the source of truth for what is already added)
5. Filter: one pass drops what is already on the calendar AND what Igor already passed on
6. Present ALL survivors in a numbered table
7. User approves by number
8. **Record the answer to `state.json`**: everything presented and not picked → `declined`, and
   the newest newsletter issue read → `newsletters`
9. Add approved events using `events-add` skill
10. Update Coda using `events-coda` skill
11. **Commit and push `state.json`**: always, no asking (Step 10 below)

## Step 1: Read Bookmarks

**Read fresh each time**: the bookmark list is not static, the user adds/removes sources between runs.

`$BOOKMARKS_FOLDER` is a `/`-separated path of folder names (e.g. `talllinn.dev/Sources`). Walk into each folder by name:

```bash
# Walk into each folder of BOOKMARKS_FOLDER (e.g. "talllinn.dev/Sources") by name, then list its URLs
jq -r --arg folders "$BOOKMARKS_FOLDER" '
  def into($names): if $names == [] then . else .children[] | select(.name == $names[0]) | into($names[1:]) end;
  .roots.bookmark_bar | into($folders | split("/")) | .children[] | .url
' "$BOOKMARKS_FILE"
```

## Step 2: Crawl Each Source

For each bookmark URL, open it in the browser and figure out what's on the page. Don't rely on hardcoded per-site logic: read the snapshot and extract events based on what you see.

**Browser:** use the skills-kit browser, session `$PLAYWRIGHT_CLI_SESSION` when that is set, else `tallinn-dev`, whose
persistent profile keeps Igor's logins. Reach it only through the repo's `node_modules/skills-kit/src/browser.ts` and
`node_modules/skills-kit/src/tab.ts`, never through a `playwright-cli` on PATH. Check
that it's open, and start it if that session isn't listed:

```bash
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/node_modules/skills-kit/src/browser.ts" list
# only if that session isn't listed:
bun "$TALLINN_DEV_ROOT/node_modules/skills-kit/src/browser.ts" open about:blank --headed
```

Other chats may be using the same browser, and plain playwright-cli commands (`goto`, `snapshot`,
`click`, `eval`) act on whichever tab is current, so do all page work in a background tab of your
own and never touch tabs you didn't open. Pick a tag no other chat uses, like `crawl-<HHMM>`, and
keep that one tab for the whole crawl:

```bash
TAB="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}/node_modules/skills-kit/src/tab.ts"
bun "$TAB" open crawl-1830 "<source url>"
bun "$TAB" run crawl-1830 <<'JS'
async (p, env) => {
  return await p.locator('body').ariaSnapshot();
}
JS
bun "$TAB" close crawl-1830   # at the end of the crawl
```

`p` is the tab's Playwright Page, and `run` prints what the function returns: `p.goto(url)` moves
on to the next source, `p.locator('body').ariaSnapshot()` is a snapshot, `p.evaluate(...)` runs DOM
extraction, `p.screenshot({ path: env.shots + '/<name>.png' })` saves a screenshot for a visual
check, and locators click. For network details, catch the request while the page loads:
`const [req] = await Promise.all([p.waitForRequest(/<url pattern>/), p.reload()])`.

Crawls need logins for Facebook, LinkedIn, Discord and Superhuman Docs. If a page asks for
sign-in, first run `bun ~/Projects/dotfiles/claude/browser-state.ts restore`, which adds back
the cookies the browser lacks from its newest iCloud backup, and reload. Only if it still asks,
pause and ask Igor to sign in in that browser's own window (it runs headed): signing in to his
everyday browser doesn't carry over. Never switch to a fresh profile.

**Collect ALL candidates across ALL sources before presenting to user.**

Keep a running list of candidates:

```
candidate = { title, date, url, source_url, location (if available) }
```

**Every candidate MUST have a URL.** If you can see an event title/date but don't have a direct link, click into it or extract the href from the snapshot before moving on. A candidate without a URL is incomplete: the user needs URLs to review events and the add-event skill needs them to extract details.

### General approach for every source

**NEVER skip sources, not even if they feel noisy, time-intensive, or you think you already have enough candidates.** Every source is bookmarked for a reason. If a page requires login, ask the user to log in. If a source requires many clicks or scrolls (Fienta, LinkedIn), do the work: that's the whole point of crawling. "I have 30 candidates already" is NOT a reason to skip remaining sources.

1. Navigate to the URL in browser
2. Handle cookie banners / popups (dismiss them)
3. Take a snapshot
4. Look for event listings: titles with dates, links to event detail pages
5. Extract future events and ignore past ones
6. If the page has pagination or "load more", scroll/click to get more (see limits below)
7. **Don't dismiss posts based on post age**: a post from weeks ago may promote an event that's still in the future. Always check the actual event date, not the post/publish date. Click through to the event link if the date isn't clear from the post itself.
8. **Scroll feeds deeply**: for any feed-style page (FB pages, LinkedIn, groups), scroll **at least 5 times** before moving on. Events are often 3-4 posts down, not at the top. Don't stop after seeing just the first 1-2 posts.
9. **When unsure if an event fits, open its detail page** to investigate before excluding it.
10. **Paid conferences are fine** if they're real community/industry events. Only exclude paid online training courses (e.g. ISTQB certification at €1000+).

### What to look for in snapshots

- Links containing `/events/`, `/event/`, or pointing to known event platforms (luma.com, eventbrite.com, fienta.com, meetup.com, facebook.com/events)
- Date patterns near link text (e.g., "Mar 26", "26.03.2026", "Thursday 2 April")
- Event card patterns: heading + date + location grouped together
- For social feeds (FB groups, LinkedIn posts): scan posts for shared event links
- **Programs, accelerators, and initiatives** (e.g. "ScaleUP Program", "Incubator Batch"): these often have kickoff events, demo days, pitch nights, or application deadlines with public events attached. Follow the link and check for specific dates/events inside.
- **Job shadow weeks, career days, and open-door events at tech clusters** (e.g. Ülemiste City, Tehnopol): these are relevant if they take place in a tech/startup hub where the participating companies are predominantly tech companies. Include them even if the event itself isn't strictly "about" technology.

### Per-source crawling notes

**IMPORTANT: Do NOT dismiss sources after a surface-level scan. Be thorough: paginate, scroll, and dig into each source.**

- **Default**: Extract what's visible on the first page load. If there's a clear "Show more" or pagination, go up to 5 pages deep.
- **Eventbrite** (`eventbrite.com`):
  - Paginate through **at least 4 pages** of results
  - Stop when you start seeing only Helsinki/Finland events
  - curl is enough: every search page (`?page=N`) carries an `application/ld+json` ItemList with
    name, startDate, location and url for each card. Results ran out at page 5 in Sep 2026.
  - The CDN serves stale copies of event pages: two curls of one event returned Oct 9 and Oct 16.
    When a date disagrees with the calendar, confirm it in the logged-in browser before acting.
  - HackerX "Tallinn" is a template listed in 175+ cities (no venue, only €495+ employer tickets,
    21:00 start). It is not a local event; leave it out. WomenHack "Tallinn - Employer Ticket" is
    the same pattern (address "Job Fair, Tallinn", €727 employer tickets, seen 2026-11-26), and so
    is "Integrating Blockchain and AI | Tallinn" by Blockchain Smart Solutions (3,960 events,
    "Online Event, Tallinn", €399).
- **ECB** (`ecb.ee/calendar`): Goldmine of tech conferences.
  - Scan the full table for tech keywords (cyber, digital, AI, startup, blockchain, fintech, smart, IoT, cloud, etc.)
  - **Check ALL future years** in the year dropdown: click the search button to switch years. ECB lists events years in advance (2027, 2028, etc.)
  - Each table row has a "WWW" column (3rd column) with a direct link to the event website: **always extract that URL**, don't link to the ECB calendar page itself
  - curl works for every year: `?filter=1&fyear=2027&fmonth=&fcity=&fvenue=`. The page holds one
    table per month, so parse all of them, not just the first.
- **Fienta** (`fienta.com`):
  - Click "Load more" **at least 10 times** to see events up to 2 weeks out. The UI is Estonian:
    the button reads `Lae veel üritusi`. About 22 clicks reach three weeks out (~400 cards).
  - The first page only shows today's events
  - Scan all loaded events for tech relevance: tech events are mixed in among cultural ones
  - Cards are `article.event-card` with the link inside. Collect them all with `p.evaluate` in a
    `tab.ts run`, send its output to a file, and scan the titles there instead of reading snapshots.
  - Series cards say "+ mitu hilisemat aega" and link to `/s/<slug>`. The series HTML has one
    JSON-LD Event block per session (startDate, endDate, per-session url, correct DST offsets).
  - The public API beats clicking: `https://fienta.com/api/v1/public/events?starts_from=YYYY-MM-DD`
    returns 1000 events from that date on, from every country (`country` and `city` are ignored).
    Page by passing the last returned date as the next `starts_from`; six calls reached Feb 2027 on
    2026-10-31. Keep Estonian venues by `venue`/`address`; `price_from_string` and
    `organizer_name` help spot paid courses.
    The bookmark is `city=tallinn`, so present only Tallinn venues: on 2026-11-07 the API also
    returned about 100 Arunädal (Eesti.ai AI week) sessions all over Estonia.
- **Luma** (`luma.com/tech`, `luma.com/discover`, specific calendars):
  - The 2-week limit applies **only to global/international event listings** (major events, popular calendars)
  - The **"Nearby Events" section shows local Tallinn events**: extract ALL of them regardless of date, since there are very few
  - **Nearby Events is lazy-loaded**: after navigating, you MUST `window.scrollTo(0, document.body.scrollHeight)` and wait ~2 seconds before reading the section. On first load `body.innerText` shows just the heading followed immediately by the footer (`"Nearby Events\nDiscoverPricingHelp\nGet the App"`): that means the cards haven't fetched yet, NOT that there are no local events. Do not treat this as empty.
  - Nearby events render as `button` elements in snapshots without visible hrefs: **extract the `/url:` from the nested `link` element** (e.g. `/url: /yurdrxp2` → `https://luma.com/yurdrxp2`), or click the button to navigate
  - For **specific Luma calendars** (e.g. `luma.com/EstoniAI`), extract ALL upcoming events: these pages are small
  - The API is faster than the page and needs no auth:
    `https://api.lu.ma/discover/get-paginated-events?latitude=59.437&longitude=24.7536&pagination_limit=50`
    returns every Tallinn-area event (follow `has_more` / `next_cursor`); add
    `&discover_category_api_id=cat-tech` for `luma.com/tech`. For a calendar, read
    `calendar.api_id` from the page's `__NEXT_DATA__`, then call
    `api.lu.ma/calendar/get-items?calendar_api_id=<id>&period=future`. The full description is
    `description_mirror` (ProseMirror JSON) in `__NEXT_DATA__`.
  - `api.lu.ma` rate-limits after a few quick calls ("You've exceeded our rate limit", seen
    2026-11-26 after the two discover pages). Event and calendar pages on `luma.com` still load
    then: read a calendar's "Upcoming" list in the browser, and curl an event page for its
    `__NEXT_DATA__`.
  - **Private events never show up in discover.** Hosts' profiles list them. LIFT99's is
    `api.lu.ma/user/profile/events-hosting?user_api_id=usr-iF2XpCioWMMbHzf&period=future`, which
    is the only place Women in AI #5 appeared. Startup Estonia's event pages also link to private
    Luma events.
  - `start_at` is **UTC**. Estonia is UTC+3 from the last Sunday of March to the last Sunday of
    October and UTC+2 otherwise, so use the offset of the event's own date.
- **Meetup** (`meetup.com`): read `__NEXT_DATA__` → `props.pageProps.__APOLLO_STATE__`, the
  `Event:*` keys. The find page only yields ~15-28 events; untitled `Event:*` stubs are the
  recurring Daily Meetups social series. The Technology category (`&categoryId=546`) is a quick
  cross-check. Group pages with no upcoming events show past ones instead, so check the dates.
- **Facebook groups/feeds**:
  - Feed content renders as empty `blockquote: Facebook` placeholders in accessibility snapshots.
    Read post bodies from `[data-ad-preview=message]` with `p.evaluate`, on pages and groups
    alike: since Oct 2026 the `innerText` of `[role=feed] > div` is just "Facebook Facebook…".
    Scroll in small steps and collect as you go, because the feed unloads posts. Open groups with
    `?sorting_setting=CHRONOLOGICAL` (the default "Most relevant" order surfaces year-old posts).
    For a post's links, climb from the message to the ancestor containing "Write a comment".
    Screenshots are the fallback.
  - For pages with an Events tab, check the Events tab first, then **always also check the main feed**, because some pages post event links but don't create formal FB events (e.g. EstoniaWEB3, Palo Alto Club)
  - Page events live at `/<page>/upcoming_hosted_events`, group events at `/groups/<id>/events`.
    Scope `a[href*="/events/"]` to `[role=main]`: the notifications panel injects other people's
    event links into every page.
  - Page feeds load in a different order on each visit and `innerText` timestamps are obfuscated,
    so the first post is not necessarily the newest. Confirm a post's age from a screenshot when it
    matters.
  - **URL extraction**: event cards in snapshots have truncated titles but include a `link` element with `/url:`. Always extract that URL. For feed posts with event links visible only in screenshots, navigate to the post to get the actual URL
- **LinkedIn feeds**:
  - For company pages with an Events tab, check events first, then also scroll the posts feed
  - Snapshots generally work better than Facebook, but take a screenshot (`p.screenshot`) if content appears empty
  - Company post pages: split `main.innerText` on `/\nFeed post number \d+\n/` (Oct 2026; the DOM
    has no `data-urn`). Profile activity pages (e.g. `laurikoobas/recent-activity`) split on
    `\nFeed post\n`. Read each post's relative age ("2w", "3mo"): company feeds sort by "Top", not
    by date.
- **K-space** (`wiki.k-space.ee`):
  - Chaostreffs is a valid recurring event (every Thursday): check the wiki page to confirm it's still running
  - Check the calendar's recurring event RRULE and **extend the UNTIL date to ~6 months from today**
    if needed. The series' own id is the `recurringEventId` of its dates in a calendar listing
    (such as the Step 4 dump). Read its rule, then write it back with only `UNTIL` changed;
    patching the series changes all its dates:
    ```bash
    GWS="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}/node_modules/skills-kit/src/gws.ts"
    SERIES=$(jq -n --arg cal "$GOOGLE_CALENDAR_ID" '{calendarId: $cal, eventId: "<recurringEventId>"}')
    bun "$GWS" calendar events get --params "$SERIES" | jq .recurrence
    bun "$GWS" calendar events patch --params "$SERIES" \
      --json '{"recurrence": ["RRULE:FREQ=WEEKLY;UNTIL=20270531T205959Z;INTERVAL=1;BYDAY=TH"]}'
    ```
  - Also check for one-off events on the events page
  - The wiki's public calendar lists everything, one-offs included:
    `https://calendar.google.com/calendar/ical/m5irb4eke9npgk25nrb4qh41v4@group.calendar.google.com/public/basic.ics`
- **Tehnopol**: the bookmarked `/sundmused/` redirects to an empty club page. The real list is
  `https://www.tehnopol.ee/en/events/` (curl works).
- **Startup Estonia** (`startupestonia.ee/our-event/`): the listing card shows the event date,
  while the detail page's "Date:" is the publish date. Detail pages often link to a private Luma
  event with the real time and venue.
- **EstBAN** (`estban.ee/calendar/`): the page renders only the current month. Read its public
  Google Calendar instead (decode the `eid` link parameter from base64 if the id ever changes):
  `https://calendar.google.com/calendar/ical/estban.ee_qes79fn8gr41vas5j6cdtptfps%40group.calendar.google.com/public/basic.ics`
- **Discord**: accessibility snapshots render poorly, but DOM extraction works.
  - Each message is `li[id^="chat-messages-"]` with `time[datetime]` and `[id^="message-content-"]`,
    so `p.evaluate` gives exact timestamps. Screenshots are the fallback.
  - **Newest messages are at the BOTTOM.** Set the message scroller's `scrollTop = 0` repeatedly
    to load older posts, until you've seen at least the past month.
  - Server events: click the `div.basicChannelRowLink__*` row that reads "N Event(s)" and read
    `[role=dialog]`. `discord.com/events/...` links only bounce to #welcome.
  - **Messages get edited.** The Tartu Game Dev Meetup moved from Sep 30 to Oct 8 through an edit
    of the original post (2026-09-28). Re-read the message behind every calendar entry that came
    from Discord, and move the entry when its date changed.
  - If a message mentions an event elsewhere, **navigate to the linked URL to confirm details**.
- **WhatWhen** (`whatwhen.events`): the highest-yield single source, an Estonian tech-event
  aggregator that pulls from Fienta, Luma, Meetup, Eventbrite, Tehnopol, TalTech,
  inkubaator.tallinn.ee and more. Cards are clickable `div`s with **no `href`**, so scraping the
  DOM gets you nothing. Hit its Supabase API instead and get every event in one request:

  ```bash
  KEY='eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InR0Z3Nna3NsYmJ4dWd2amN6dXZyIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzgxNDIxMjgsImV4cCI6MjA5MzcxODEyOH0.scDPpQCPtEcRT5bvMC8JhE_NLZsbF4pjBRg-b7C09YU'
  curl -s -X POST "https://ttgsgkslbbxugvjczuvr.supabase.co/rest/v1/rpc/search_events" \
    -H "apikey: $KEY" -H "authorization: Bearer $KEY" \
    -H 'content-type: application/json' -H 'content-profile: public' \
    -H 'Origin: https://whatwhen.events' -d '{"q":""}'
  ```

  Returns ~100 events with `title`, `start_at`, `venue`, `city`, `source_event_url`,
  `description`, `also_seen_on`. It's a public anon key baked into the page; if it stops working,
  re-read it from the page's own `rpc/search_events` request, in a `tab.ts run` on
  `https://whatwhen.events`:
  `const [req] = await Promise.all([p.waitForRequest(/rpc\/search_events/), p.reload()]); return req.headers().apikey;`

  Two caveats: it lists **online and foreign** events too (filter to in-person Estonia), and its
  records can be **phantom**: see the phantom-events warning in Step 6. Because it aggregates
  sources you also crawl directly, expect heavy overlap; that overlap is useful corroboration.

  It also stamps `inkubaator.tallinn.ee` events with a **placeholder date** (the 1st of the month,
  06:00). Open the incubator page for the real date before presenting one.

  Its times for Tehnopol events run an hour early (09:30 shown as 08:30, 14:00 as 13:00, seen
  2026-11-07). Take times from tehnopol.ee.
- **Kood Letter** (`koodletter.com/archives`): a monthly newsletter whose issues end with an
  "Upcoming Events" list (title, link, date, venue). Read only the issues that came out since the
  last crawl: `newsletters["https://koodletter.com/archives"]` in `state.json` names the newest
  issue already read, and Step 7 moves it on. The feed `https://koodletter.com/rss.xml` lists the
  issues newest first: read every item above the stored `url`, and with no entry yet, only the
  newest. No new issue means nothing to read, and the source still counts as crawled. curl works
  for the feed and the issues.
  - An issue comes out early the next month (#10 "November 2026" on 1 Dec) and lists events up to
    about two months ahead. Skim its news part too, though it is mostly about the past month.
  - Many items link to `tallinn.dev/estonia-it-events-8`, our own calendar: those events are on it
    already, often under another title. For items linking to `whatwhen.events/events/<slug>`, find
    the event in the WhatWhen API above and take its `source_event_url`.

## Step 3: Verify ALL Sources Were Crawled

**STOP and check before proceeding.** Go through the full bookmark list from Step 1 and confirm every single URL was visited. If ANY source was skipped, for any reason (felt noisy, seemed time-intensive, "enough candidates already", context getting long), go back and crawl it NOW before moving on.

This is a known failure mode: after crawling 20+ sources and collecting many candidates, there is a strong temptation to skip the remaining "hard" sources (Fienta with 10+ load-more clicks, LinkedIn feeds, Discord). These are exactly the sources most likely to have unique events not found elsewhere. Do not proceed to deduplication until every source has been visited.

## Step 4: Dump the calendar

The calendar is the source of truth for what is already added. Dump it once: Step 5's filter
does the actual matching, so there is no separate hand-rolled dedup pass to get wrong:

```bash
export TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
set -a && source "$TALLINN_DEV_ROOT/.env" && set +a

# MUST use --page-all and RFC3339 times with an offset (a bare date is a 400 Bad Request).
# singleEvents lists every date of a recurring event (Chaostreff) as an entry of its own.
# Range: today → a few years out, because ECB lists conferences years in advance.
bun "$TALLINN_DEV_ROOT/node_modules/skills-kit/src/gws.ts" calendar events list --page-all --page-limit 100 \
  --params "$(jq -n --arg cal "$GOOGLE_CALENDAR_ID" --arg from "$(date -I)T00:00:00+02:00" \
    '{calendarId: $cal, timeMin: $from, timeMax: "2029-12-31T23:59:59+02:00",
      singleEvents: true, orderBy: "startTime", maxResults: 2500}')" > /tmp/calendar.json
```

gws writes one JSON object per page, one per line, with the events in `items`; `candidates.ts`
reads them all. Every event created by `events-add` has its URL on the first line of the
description, which is what makes URL-level matching possible.

`--page-all` stops after `--page-limit` pages (10 if not given). If the file's last line still has
a `nextPageToken`, the dump was cut short: raise the limit and dump again.

## Step 5: Filter

### Candidate memory: run this FIRST, before any human judgement

**Igor should never be shown the same event twice**: neither one already on the calendar, nor
one he was offered and passed on. If he was offered something and did not ask for it, that is a
"no" and it must never resurface. Don't re-derive the logic, run the helper:

```bash
# write the crawled candidates to /tmp/candidates.json first:
#   [{ "title": ..., "date": ..., "url": ..., "source_url": ..., "location": ... }]
# /tmp/calendar.json is the dump from Step 4.
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/events-crawl/candidates.ts" filter \
  "$TALLINN_DEV_ROOT/events-crawl/state.json" /tmp/candidates.json /tmp/calendar.json > survivors.json
```

It prints `SHOW n / HIDE n` plus a one-line reason per hidden event to stderr, and the
survivors as JSON on stdout. **Present only the survivors.** Mention the hidden count in the run
summary (e.g. "26 suppressed: 4 already on calendar, 22 previously declined") so the filter is
visible, never silent.

**The calendar is the source of truth for what is already added**: `state.json` does NOT mirror
it. Every event written by `events-add` carries its URL on the first line of the description, so
the calendar is a complete URL index (verified: 231/231 non-Chaostreff events). This matters:
if Igor deletes an event from the calendar it becomes offerable again, which is correct. A
mirrored "added" list would silently suppress it forever.

Always pass `calendar.json`. Without it the filter warns and only applies `state.json`, so
already-added events would come back.

Matching is deliberately layered, because the same event reappears in different clothes:

| Layer | Source | Catches |
| --- | --- | --- |
| Normalized URL **+ year** | calendar, then `declined` | utm/fbclid params, `www.`, trailing slash, `/et/` vs `/en/`, http/https |
| Normalized title **+ year** | calendar, then `declined` | same event surfaced via a different link (e.g. ECB links a Facebook post one year and the official site the next) |
| `banned_series` | `state.json` | whole recurring series / organizers, by title phrase, scoped to one source or `*` |

**The year is part of the key on purpose.** Declining *Cloud Tech Tallinn 2027* must NOT hide
*Cloud Tech Tallinn 2028*: annual conferences are the norm here. Series bans ignore the year.
The same goes for links, because organizers reuse them: Fienta sells W3N 2027 at
`fienta.com/w3n-2026`. A link hides an event only when the years match or one of them is unknown.

**Aliases.** Occasionally a source lists an event that IS on the calendar but under a different
title, date *and* URL, so neither layer matches: e.g. ECB carries a phantom `02.10` row for the
Tallinn Design Festival conference that actually runs `01.10`. Record those in `declined` with
`reason: "duplicate-of-calendar-event"` and a `note` naming the real entry.

### Blocked organizers: hard exclusions

**Drop these silently, no matter how tech-relevant they look.** These override "when in doubt, INCLUDE" below: do NOT surface them as candidates for the user to judge.

| Organizer | Identifying markers | Reason |
| --- | --- | --- |
| **Tallinn Tech Social** / IT Social | `itsocialevent.com`, Eventbrite organizer "Tallinn Tech Social", socials `@tech.social.event`, titles like "Tallinn Tech Mixer and Social (Tech / AI / Data / IT)" | Reported scam (2026-08-03): sells cheap tickets (€3–5) to events that don't happen. No named organizer, dead WhatsApp/Facebook/Discord channels, fake "5/5 on TrustPilot" badge linking to no reviews, AI-generated blog filler. Reported to Eventbrite by an attendee. Recurring weekly series that will keep reappearing on Eventbrite crawls. |
| **MUD Events** | Eventbrite organizer "MUD Events" (`eventbrite.com/o/37845888663`), titles like "Business Networking - Startups, Investors & Tech", venue "TECH HUB - Telliskivi 60a/5" | Removed by user request (2026-08-03). Paid-ticket franchise networking: template description reused across cities ("part of a global series hosted in major cities worldwide"), no named host. Not a confirmed scam like the above, but not a real local community event either, so don't list it. Recurring weekly series. |

When a blocked organizer's event is found, note it in the run summary as blocked (so the user knows the filter fired) but never add it to the calendar.

**Signals that should make you check an organizer before adding** (not auto-blocks: investigate, and ask the user if unsure):

- Paid ticket for a generic "networking / mixer / social" event with **no named organizer or host** anywhere
- Franchise-style copy ("part of a global series hosted in major cities worldwide") with a template description reused across cities
- Rating/trust badges that don't link to a real profile
- Community links (Discord/WhatsApp/Telegram) that are empty or have no activity

Remove candidates that are NOT IT/tech/startup related. Keep events about:

- Software development, programming, coding
- AI, machine learning, data science
- Startups, entrepreneurship, venture capital, pitch events
- Tech meetups, hackathons, conferences
- IT infrastructure, cybersecurity, cloud
- Design/UX in tech context
- HealthTech, FinTech, EdTech, GreenTech (tech verticals)
- Blockchain, Web3, crypto

Kids/student tech events (camps, school hackathons) are fine: they get a "student" label in Coda. These are uncommon but valid.

**Non-public events are also fine**: university seminars, invite-only meetups, career events at tech companies, etc. Many people can have access to these and they're still valuable to list. Don't filter out events just because they seem "internal" or targeted at a specific audience (students, alumni, employees).

Remove events about:

- Pure business/marketing with no tech angle
- Concerts, theatre, sports, cooking
- Non-tech networking
- Job fairs that aren't tech-specific
- **Paid training courses** (e.g. ISTQB certification at €1000+, professional certification programs). Paid conferences (at any price) are fine if they're real community/industry events.
- **Paid online-only events** listed on Eventbrite or similar: only include in-person or hybrid events in Estonia

**When in doubt, INCLUDE the candidate**: the user will make the final call.

## Step 6: Present Candidates

### Validate every link first (MANDATORY)

**A URL that returns HTTP 200 is NOT proof the event exists.** Several Estonian sites soft-404:
they serve a "page not found" page *under a 200 status*. `taltech.ee` is the known offender:
`taltech.ee/events/<slug>` answers 200 and redirects to `/palun-otsi-uuesti` ("please search
again"). A status-code check sails straight past it.

```bash
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/events-crawl/check_links.ts" survivors.json
```

It flags `soft404-url` / `soft404-body` (dead), `http-4xx`, `tiny-Nb` (suspiciously small page)
and `needs-browser`. Resolve every flag before presenting:

- **`soft404-*`** → the page is dead. Find the real URL; if there isn't one, drop the candidate.
- **`needs-browser`** (facebook / linkedin / instagram / discord) → **not** broken. These return
  400 to cookie-less curl; confirm them in the logged-in Playwright browser instead.
- **`tiny-Nb`** → usually a JS-rendered SPA, not an error. Check the `<title>` and
  `og:description` in the raw HTML: that alone often confirms the event and yields a better
  venue/date than the listing had (this is how MängudeÖÖ's "T1 Venue, 16+ speakers" was found).

**Never present a link you have not seen resolve.** Igor clicks these to review events, and a
dead link means both a wasted click and a candidate that may not exist at all.

### Phantom events from aggregators

Aggregator databases contain **invented events**. `whatwhen.events` is LLM-scraped and has been
caught storing events whose URL was guessed from a slug pattern rather than followed from a real
link. The tell-tale shape:

```jsonc
"source_event_url":    "https://taltech.ee/events/developer-conference-2026",
"external_ticket_url": "https://taltech.ee/tickets/developer-conference-2026",
"image_url":           "https://taltech.ee/images/developer-conference-2026.png",
"description":         "Lehekülge ei leitud",   // the 404 page, saved as the description
"also_seen_on":        []                        // nothing corroborates it
```

Three URLs that are the same slug in three different directories, a 404 page's text sitting in
the `description`, and an empty `also_seen_on`: that event does not exist. Check `description`
and `also_seen_on` on every aggregator-only candidate, and corroborate against a second source
(the organizer's own site, ECB, Fienta) before presenting. Two such phantoms were caught in the
2026-09-05 crawl ("Developer Conference 2026", "Startup Workshop"), both attributed to TalTech.

After ALL sources have been crawled **and every link validated**, present the full candidate list
as a numbered table.

**NEVER bold, star, highlight or otherwise emphasise individual rows.** Every candidate gets
identical formatting: plain text, no `**`, no ⭐/🔥, no "(recommended)" annotations, no
reordering to put "interesting" ones first. Igor found this actively confusing: emphasis with no
stated criterion reads like it means something official (already on calendar? higher priority?
organizer he knows?) when it is really just the model's own hunch. He picks the events; the
table's only job is to list them neutrally in date order. If something genuinely needs a caveat
(unclear date, suspicious organizer, possible duplicate), say it in the notes **below** the
table, not as formatting inside it.

```
| # | Event | Date | Location | Source |
|---|-------|------|----------|--------|
| 1 | AI Meetup Tallinn | Apr 15, 18:00 | LIFT99 | luma.com |
| 2 | Startup Pitch Night | Apr 20, 17:00 | Tehnopol | tehnopol.ee |
| ... | ... | ... | ... | ... |
```

Also note:

- Any sources that were skipped (page errors, etc.)
- Total sources crawled vs skipped

Format:

```
| # | Event | Date | Location | URL | Source |
|---|-------|------|----------|-----|--------|
| 1 | ... | ... | ... | https://... | ... |


✅ Crawled: 30/30 sources
```

Then ask: **"Which events to add?"**

**Before asking, save the presented list verbatim** (same order as the numbers shown): Step 7
needs it to work out what was ignored:

```bash
cp survivors.json /tmp/presented.json
```

## Step 7: Record the answer (MANDATORY: do this before adding)

Igor answers by number ("add 1 2 5", "1,4,9 skip others"). Everything presented and **not**
picked counts as declined: silence is a "no", that is the whole point of this step.

```bash
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/events-crawl/candidates.ts" record \
  "$TALLINN_DEV_ROOT/events-crawl/state.json" /tmp/presented.json "add 1 2 5"
```

The rest → `declined` with `reason: "ignored"`. **Approved events are not written to
`state.json`**: once they land on the calendar in Step 8, the calendar is their record. If an
add fails, the event correctly shows up again next crawl.

Run this **even if he picks nothing** ("none of these" → all declined).

If the crawl read newsletter issues, mark the newest one read, even when none of its events made
the table. Do it here with the answer, not during the crawl, so a crawl that stops before Igor
answers reads the issue again next time:

```bash
TALLINN_DEV_ROOT="${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
bun "$TALLINN_DEV_ROOT/events-crawl/candidates.ts" issue "$TALLINN_DEV_ROOT/events-crawl/state.json" \
  https://koodletter.com/archives https://koodletter.com/newsletters/koodletter_nov26/ "Kood Letter #10 November 2026"
```

Edge cases:

- **He replies to only part of the batch, then adds more later** ("also add 5"): run
  `unskip` for that one, then add it normally.
  ```bash
  bun candidates.ts unskip state.json "https://luma.com/xyz"   # url or title fragment
  ```
- **He never answers the batch at all** and asks for something unrelated: do NOT record
  declines or mark newsletter issues read: an unanswered batch is not a rejection. Keep
  `presented.json` and ask next time whether to drop it.
- **He wants a whole recurring series gone** ("stop showing me this", "ban that organizer"):
  ```bash
  bun candidates.ts ban state.json "The Founders Room" "The Founders Room (paid weekly)" "*"
  ```
  Use the source bookmark URL instead of `*` to scope the ban to one source.
- **A declined event turns out to be wanted**: `unskip` it. The file is plain JSON: hand-editing
  or deleting an entry is perfectly fine.

## Step 8: Add Approved Events

For each approved event, use the `events-add` skill flow:

1. Open the event URL in browser
2. Extract full details (click "See more" on FB, etc.)
3. Resolve location via skills-kit's `places.ts`
4. Check for duplicates (should be clean but double-check)
5. Create calendar entry

## Step 9: Update Coda

**Auto-proceed: after all approved events are added in Step 8, immediately proceed to this step without asking the user.**

After all events are added, run the `events-coda` skill to:

1. Trigger Google Calendar sync
2. Auto-archive past events
3. Label new events
4. Add missing links

## Step 10: Commit and push (MANDATORY, always at the very end)

**Auto-proceed and do NOT ask.** Igor has standing authorization to commit *and push* this
skill's own changes at the end of a crawl. He asked for it explicitly, so pushing here is not an
action that needs confirming.

Every crawl mutates `events-crawl/state.json` (the declines recorded in Step 7). That file is the
whole point of the candidate memory, and an uncommitted or unpushed `state.json` is a silent time
bomb: the next crawl on another checkout re-offers everything Igor already passed on.

Run git from the repository root, not through a skill symlink (`git -C ~/.claude/skills/...` fails
with *"pathspec is beyond a symbolic link"*):

```bash
cd "${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"
git add events-crawl/
git status --short          # sanity-check before committing
git commit -m "events-crawl: record <N> declines from the <YYYY-MM-DD> crawl"
git push
```

- Commit message convention is `events-crawl: <lowercase imperative summary>`; match the existing
  log (`git log --oneline -5`).
- **Stage only `events-crawl/`.** Never `git add -A`; unrelated work in the repo is not yours to
  commit. If the crawl also changed `events-add/` or `events-coda/`, stage those too, but nothing
  else.
- If the working tree has unrelated modified files, leave them alone and say so in the summary.
- If the push is rejected (someone else pushed first), `git pull --rebase` then push again.
- Mention the commit hash in the run summary so Igor can find it.

## Candidate memory: `state.json` schema

Lives at `events-crawl/state.json`, next to this file. Committed to git (these are public
events, so there's no privacy concern, and history makes a bad entry easy to undo). Plain JSON on
purpose: hand-editing and `git diff` are the recovery tools.

**No `added` list.** The calendar already records what was added, and mirroring it here would go
stale the moment Igor deletes something.

```jsonc
{
  "declined": [
    { "url": "https://...", "title": "...", "year": 2026,
      "reason": "ignored",           // "ignored" = presented and not picked
                                     // "duplicate-of-calendar-event" = alias, see Aliases above
      "declined_at": "2026-08-27",
      "note": "optional: for aliases, name the real calendar entry" }
  ],
  "banned_series": [
    { "match": "founders room",      // normalized phrase, matched as substring of the title
      "label": "The Founders Room",  // human-readable, used in reports
      "source": "*",                 // bookmark URL to scope the ban, or "*" for global
      "banned_at": "2026-08-27",
      "why": "Paid weekly generic founder networking" }
  ],
  "newsletters": {
    // bookmark URL of a newsletter archive -> its newest issue already read (Step 7 sets it)
    "https://koodletter.com/archives": {
      "url": "https://koodletter.com/newsletters/koodletter_nov26/",
      "title": "Kood Letter #10 November 2026",
      "checked_at": "2026-12-04" }
  }
}
```

`match` must be run through the same `normalize()` the filter uses: the `ban` subcommand does
this for you, so prefer it over editing by hand.

Helper (`events-crawl/candidates.ts`), all five subcommands:

```bash
bun candidates.ts filter state.json candidates.json calendar.json > survivors.json
bun candidates.ts record state.json presented.json "add 1 2 5"
bun candidates.ts ban    state.json "<phrase>" "<label>" [source_url|*]
bun candidates.ts unskip state.json "<url or title fragment>"
bun candidates.ts issue  state.json <archive url> <issue url> "<issue title>"
```

## Common Pitfalls

- **Presenting an event Igor already ignored**: the single biggest annoyance for him. Always run
  the Step 5 `filter` before presenting, and always run the Step 7 `record` after he answers. If
  `record` is skipped, every ignored event comes back on the next crawl.
- **Bolding or highlighting "interesting" rows in the candidate table**: never do this. Emphasis
  with no stated criterion looks like it carries official meaning and just confuses the choice.
  All rows get identical plain formatting; caveats go in the notes below the table. See Step 6.
- **Presenting a link you never saw resolve**: run `check_links.ts` before every batch. Trusting
  HTTP 200 is not enough: `taltech.ee` soft-404s with a 200 to `/palun-otsi-uuesti`. Igor spotted
  a dead link in the 2026-09-05 batch that a status-code check had passed.
- **Trusting an aggregator's event without corroboration**: `whatwhen.events` has stored events
  whose URL was guessed from a slug pattern, with the fetched 404 page saved as the
  `description` and an empty `also_seen_on`. Always check those two fields. See Step 6.
- **Ending a crawl with `state.json` uncommitted**: the declines silently don't persist for
  anyone else, and the next crawl re-offers events Igor already rejected. Always finish with
  Step 10 (commit **and** push); it is authorized, so don't stop to ask.
- **Running git through an agent-skill symlink**: run git from the canonical repository root:
  `cd "${TALLINN_DEV_ROOT:-$HOME/Projects/tallinn-dev}"`.
- **Recording declines for a batch he never answered**: an unanswered batch is not a rejection.
  Only `record` once he has actually replied with a selection.
- **Running `filter` without `calendar.json`**: it only applies `state.json` then, so events
  already on the calendar are offered again. The helper warns on stderr; don't ignore it.
- **Re-introducing an "added" list**: the calendar is the source of truth for that. A mirror
  goes stale and would suppress an event Igor deliberately deleted.
- **Hand-writing a `banned_series` match with digits or punctuation in it**: `normalize()` strips
  those, so the ban would never fire. Use the `ban` subcommand.
- **Re-adding a blocked organizer**: check candidates against the blocklist in Step 5 before presenting. The blocked series are recurring, so they resurface on every Eventbrite crawl.
- **Dismissing sources after a surface-level scan**: e.g. seeing only today's events on Fienta and giving up, or skipping ECB because it looks like a big table. Dig deeper!
- **Saving snapshot files to the repo root**: use the `.playwright-cli/` folder for snapshots (playwright-cli's default, git-ignored), don't save named snapshots to the working directory. If you need to save named snapshots, use `/tmp/` or another temp folder outside the repo.
- **Forgetting to check next year** on sources like ECB that list events far in advance
- **Not including URLs in the candidate table**: user needs URLs to review events
- **Including expensive training/certification courses** as if they were community events
- Not processing ALL sources before presenting candidates
- Including non-tech events (general ticketing sites list everything)
- Not handling login walls gracefully (skip, don't crash)
- **Assuming you're not logged in** to LinkedIn/Discord: the browser session is typically already authenticated. Always try navigating first.
- **Converting UTC times with the summer offset in winter**: Luma's `start_at` is UTC, and Estonia
  drops to UTC+2 on the last Sunday of October. The 2026-09-28 table showed an Oct 27 event at 19:00
  instead of 18:00 because +3 was applied.
- **Trusting a calendar entry sourced from a chat message**: Discord posts get edited when plans
  change. Re-read them each crawl (see the Discord note above).
- Not checking calendar for duplicates before presenting
- Trying to extract full details during crawl phase (just get links + basic info, full extraction happens in add phase)
