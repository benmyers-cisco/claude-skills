---
name: webex-recording
description: Find and extract Webex recordings. Discovery mode ("since 24h") lists new calls from both the Webex API and recordings mailed to you; extraction pulls transcript, summary, chapters, action items, plus the playback link and password. The API covers recordings you hosted AND most shared with you — only recordings forwarded by hand need Chrome on --remote-debugging-port=9222.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - Bash(curl *)
  - Bash(jq * ~/projects/webex-agent/.webex_token.json)
  - Read(~/projects/webex-agent/.webex_token.json)
  - Write(~/projects/webex-agent/.webex_token.json)
  - mcp__chrome-devtools__navigate_page
  - mcp__chrome-devtools__list_pages
  - mcp__chrome-devtools__new_page
  - mcp__chrome-devtools__take_snapshot
  - mcp__chrome-devtools__fill
  - mcp__chrome-devtools__click
  - mcp__chrome-devtools__press_key
  - mcp__chrome-devtools__wait_for
---

# /webex-recording — Find and Extract Webex Recording Content

Extract transcript, AI-generated summary, chapters, and action items from a Webex recording.
Discovery mode finds recordings you haven't processed yet across both sources.

## Dependencies

| Dependency | Purpose | Required? |
|-----------|---------|-----------|
| Webex REST API token with `spark:recordings_read` + `meeting:recordings_read` | List recordings — **yours and most of those shared with you** — with playback link, password, and a direct transcript download. Any stored OAuth token works; this skill reads one from `~/projects/webex-agent/.webex_token.json`. | The primary path for almost everything, and for discovery mode |
| [Chrome DevTools MCP server](https://github.com/anthropics/claude-code-chrome-devtools) | Browser automation to navigate Webex, enter passwords, and scrape content | Only for recordings **forwarded to you by hand** that the API can't see |
| Google Chrome | Runs with `--remote-debugging-port=9222` for CDP access | Same — forwarded-only recordings |
| Email CLI or MCP tool that can search and read your mailbox | Find the forwarded recordings the API misses, and recover links/passwords for them. This skill uses a Microsoft Graph CLI; any equivalent works. | For forwarded recordings and for discovery mode |

## The two sources — read this before anything else

A recording reaches you one of two ways, and they do not overlap:

| Source | What it covers | How to reach it |
|--------|----------------|-----------------|
| **Owned** — calls you hosted | Anything recorded on your own account | Webex REST API. Returns a recording ID, duration, `playbackUrl`, `password`, and a **direct transcript download**. No browser. |
| **Shared-and-visible** — someone else hosted, but the API returns it anyway | Most same-site meetings you attended where the host shared the recording with attendees | **Also the Webex REST API.** `hostEmail` is somebody else's; everything else works the same. No browser, no email. |
| **Shared-by-forward** — someone else hosted and mailed it over | Personal-room recordings, and anything the host sent by hand rather than sharing on the site | Email only, then the browser path. The API genuinely can't see these. |

⚠️ **The API is not limited to calls you hosted — check it first for everything.** Measured on
this account 2026-09-21: of 34 recordings the API returned for 2026-06-01 → 2026-09-21, **19 had
a `hostEmail` other than the user's own.** An earlier version of this file claimed the API "will
never return a recording from someone else's personal room" and sent every shared recording to
the browser; that was wrong and it cost browser sessions for recordings that were one `curl`
away. Filter by `hostEmail` if you want to know who hosted — don't use it to decide where to look.

**Still query both sources.** The API misses the forwarded personal-room case (confirmed: the
2026-09-16 Vinita Karbhari onboarding call is reachable only through her forwarded mail), and
email rarely carries a clean record of a call the user hosted. But run the API **first** and let
email cover the remainder, rather than splitting the work by who hosted.

## Prerequisites

**For anything the API returns** — owned or shared-and-visible: just the Webex API token above.

**For recordings forwarded by hand** (and only those), Chrome must be running with remote
debugging. Confirm the API really can't see the recording before launching it:
```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-debug \
  --remote-allow-origins='*'
```

The `chrome-devtools` MCP server must be configured in your Claude Code MCP settings (e.g.
`~/.mcp.json` or a project `.mcp.json`). Don't check for Chrome until you know the selected
recording actually needs it — most won't.

## Arguments

`$ARGUMENTS` can be:
- **A time window** → discovery mode. `since 24h`, `since 3d`, `since 2w`, or bare `24h` / `today`.
  Lists new calls from both sources and asks which to extract. **This is the common case.**
- A Webex recording URL (e.g., `https://cisco.webex.com/cisco/ldr.php?RCID=...`)
- An email search query to find one specific recording (e.g., `from:colleague weekly demo`)
- Empty — ask whether the user wants a window, a URL, or a search. **Do not assume 24 hours.**

A window can also arrive as prose on the line *after* the command (some launchers send the
user's text as a trailing message rather than as an argument). "last 14 days" sitting below
`/webex-recording` is a 14-day request — honour it. What you must never do is treat an empty
`$ARGUMENTS` as a 24-hour default when the surrounding text says otherwise.

## Step 0. Discovery mode — "what came in?"

Run this when `$ARGUMENTS` is a time window. Query both sources, merge, then let the user pick.

**Resolve the window** to an ISO-8601 UTC pair. Compute it — never hand-write a date. Set
`WINDOW` from the request first: `24h` → `hours=24`, `3d` → `days=3`, `2w` → `days=14`,
`today` → midnight local.

```bash
# Substitute the requested delta here. This example says days=14; it is NOT a default.
FROM=$(python3 -c "import datetime;print((datetime.datetime.now(datetime.timezone.utc)-datetime.timedelta(days=14)).strftime('%Y-%m-%dT%H:%M:%SZ'))")
TO=$(python3 -c "import datetime;print(datetime.datetime.now(datetime.timezone.utc).strftime('%Y-%m-%dT%H:%M:%SZ'))")
```

⚠️ **Never run this block with the example delta still in it.** If the requested window is
unclear — or arrived as loose prose after the command rather than as an argument — **ask which
window and stop.** Silently running 24 hours when 14 days was asked for looks like an empty
week: the query succeeds, the list is short, and nothing signals that the window was wrong.
Echo the resolved window in the header of the list you present so it's always checkable.

**a. The Webex API** — run this first, for owned *and* shared-and-visible recordings:
```bash
TOKEN=$(jq -r '.access_token' ~/projects/webex-agent/.webex_token.json)
curl -s "https://webexapis.com/v1/recordings?from=${FROM}&to=${TO}&max=50" \
  -H "Authorization: Bearer ${TOKEN}"
```
On **401**, refresh the token exactly as `/webex-search` does — same token file, same client
credentials — and retry once. Read `topic`, `createTime`, `durationSeconds`, `id`,
`playbackUrl`, and `password`. **Hold on to `playbackUrl` and `password` for every row you
keep** — both are required in the note (see *Link and password are mandatory*), and going back
for them later costs another API round-trip per recording.

A window wider than ~30 days needs chunking — request 2026-06-01 → 2026-09-21 in one call and
you get a partial answer, not an error. Loop in 30-day chunks and dedupe on `id`.

**b. Shared-by-forward recordings** — email, for whatever the API didn't already return. The
Graph CLI has no date flag, so the filter goes inside the KQL query. `received>=` takes a plain
`YYYY-MM-DD`:
```bash
~/.config/claude-graph/bin/msgraph email search 'webex recording received>=YYYY-MM-DD' --max 25
```
Widen the window by a day here — mail arrives after the call. Also try
`'"meeting content is available" received>=YYYY-MM-DD'`, which is the subject Webex itself
sends; the two queries catch different things, so run both and pool the results.

Recording passwords are often sitting in plain sight in the `body_preview` — grab the
**password and the `ldr.php` playback link** now rather than re-reading the message later. Both
go in the note, so a shared recording you can't produce a link for isn't finished.

**c. Merge and dedupe.** Three passes, in order:

1. **Same call in both sources.** Match on topic similarity plus a date within ~1 day. Webex
   suffixes topics with `-YYYYMMDD HHMM-N`; strip that before comparing. Keep the **owned**
   record — it has the ID and the direct transcript.
2. **Already processed.** Glob `~/claude-memory/recording-*.md` and drop anything
   already captured. The filename's `-YYYY-MM-DD` and the note's `description` are enough to
   recognise a call. This is the dedupe ledger — there is no separate state file to maintain,
   and that is deliberate.
3. **Noise.** Drop calendar invitations, "here's the deck" follow-ups, and mail that merely
   mentions a recording without linking one.

**d. Present the list.** Newest first, numbered, with source marked:

```
Calls 2026-09-04 → 2026-09-18 (14 days) — 6 new, 1 already captured (hidden)

1. [owned]  2026-03-10  15m  Architecture sync
2. [shared] 2026-03-11  62m  Program weekly cadence        (from A. Colleague)
3. [shared] 2026-03-12  48m  Partner review                (from B. Colleague)
```

Then ask which to extract. **One at a time** — a full transcript is a lot of context, and
batching them produces worse notes on all of them. If the user names several, do them in
sequence and confirm each note before moving on.

State the hidden count but don't list the hidden calls. If the window turns up nothing, say so
plainly and give the date of the most recent recording so the user knows the query worked and
the window was simply empty.

## Steps

> ### ⚠️ Hard rule: always get the full transcript
>
> **Every extraction ends with a full transcript saved to disk** at
> `~/claude-memory/transcripts/<slug>-YYYYMMDD.vtt`. Owned or shared, API or browser —
> the transcript is the deliverable. Everything else is commentary on it.
>
> **Never substitute a Webex AI summary for a transcript.** Not the summary on the playback
> page, and *especially* not the summary embedded in a forwarded "here's your recording"
> email. Those summaries are short, lossy, and written by a model that does not know what
> this work is about — they routinely drop the numbers, names, commitments, and
> disagreements that are the entire reason to read a meeting. A note built from a Webex
> summary looks complete and isn't, which is worse than no note.
>
> **A shared recording is not an excuse.** Shared means "browser path," not "summary
> path." If Chrome isn't on the debug port, that is a blocker to surface, not a reason to
> downgrade: stop, tell the user the exact launch command, and wait. Extracting three of
> six and summarizing the rest is a failed run, not a partial success.
>
> **The only acceptable transcript-less outcome** is that transcription was genuinely off
> for that call. Then say so explicitly, per-recording, in the output — "no transcript
> exists for this call; the summary below is Webex's, not mine." Never let that phrasing
> stand in for "I didn't download it."

> ### ⚠️ Hard rule: link and password are mandatory
>
> **Every recording note carries a playback link and its password**, in the detail block at
> the top, for **both** sources — a call the user hosted and a call someone else hosted and
> mailed over. There is no source for which these are optional.
>
> This is the one part of the note that can't be reconstructed from what's on disk. The
> transcript is saved locally, but `temporaryDirectDownloadLinks` expire within hours, and a
> note that names a call without a way back to it means re-running discovery — or re-finding
> the original email — just to watch 30 seconds of it. `playbackUrl` and `password` are
> durable: they keep working for as long as the recording is retained.
>
> Where each comes from:
>
> | Source | Link | Password |
> |--------|------|----------|
> | **Anything the API returns** (owned *or* shared-and-visible) | `playbackUrl` on the API record (list *or* detail) | `password` on the same record |
> | **Shared-by-forward** | the `ldr.php` href in the email body | the password in the email's Recording/Topic/Password block |
>
> ⚠️ **A recording email carries two different passwords.** The one you want sits beside the
> topic in the `Recording | Topic | Password` block ("Identity R&D All Hands quarterly
> -20260723 1540-1 · `MxVpDfW2`"). The other is the **meeting join password** from the original
> calendar invite quoted further down (`WJgpmysB548`) — it does not open the recording. If the
> string you grabbed is long or has digits mid-word, you probably took the invite's.
>
> ⚠️ **`RCID` is not the API recording ID, and mixing them up is silent.** The browser path
> gives you an `ldr.php?RCID=<32 hex>`; the API gives a *different* 32-hex `id`. Both look
> identical in a note. Label the browser one `**RCID:**`, never `**Recording ID:**` — two notes
> here recorded an RCID under that label, and `GET /v1/recordings/<RCID>` returns **404**, which
> reads as "recording deleted" when it actually means "wrong identifier."
>
> ⚠️ **Don't try to validate a playback link with `curl`.** `ldr.php` resolves the RCID in
> client-side JS: a valid RCID and a deliberately invalid one return byte-identical HTML (14,986
> bytes, same `<title>`, both mentioning "password"). Any check built on that page will confirm
> whatever you hoped. Verify a link by matching the RCID against an API record or the source
> email instead — or mark it unverified and say so on the line.
>
> **If the password is genuinely absent** — some recordings are not password-protected, and
> the API returns an empty `password` — write `**Password:** none` rather than dropping the
> line. A missing line is ambiguous: it reads as "nobody captured this" when the truth is
> "there isn't one." The same goes for the link: if no playback URL exists for a recording,
> say so on the line.

### 1. Get the recording — pick the path

**If it came from discovery mode as `[owned]`** — you already have the recording ID. Go
straight to **step 1a**. Skip the browser entirely.

**If it came from discovery mode as `[shared]`** — you have the email. Extract the URL and
password from it as below, then continue to step 2 (browser). The email almost certainly
contains a Webex AI summary; it is not the transcript and does not shorten this path.

**If `$ARGUMENTS` is a URL:**
- Use it directly
- Ask the user for the password (or check if provided after the URL)
- If it's a `cisco.webex.com` link to a call the user hosted, it's worth one API lookup
  first — the direct transcript is faster and needs no browser

**If `$ARGUMENTS` is an email search query:**
- Search email via: `~/.config/claude-graph/bin/msgraph email search "<query>" --max 1`
- Get the message ID from the search result
- Read the full message: `~/.config/claude-graph/bin/msgraph email read <message-id>`
- Parse out `href` URLs matching `webex.com` patterns (ldr.php, recordingservice, etc.) from the HTML body
- Extract password from email body text (look for "Password" label followed by text)

**If `$ARGUMENTS` is empty:**
- Ask: "A time window (`since 24h`) to see what's new, a Webex recording URL, or an email search query?"

### 1a. API recording — pull the transcript directly (no browser)

Fetch the detail record. `temporaryDirectDownloadLinks` expires, so download in the same pass:
```bash
TOKEN=$(jq -r '.access_token' ~/projects/webex-agent/.webex_token.json)
curl -s "https://webexapis.com/v1/recordings/<RECORDING_ID>" -H "Authorization: Bearer ${TOKEN}"
```

This gives `topic`, `timeRecorded`, `durationSeconds`, `playbackUrl`, `password`, and
`temporaryDirectDownloadLinks` with `transcriptDownloadLink`, `audioDownloadLink`, and
`recordingDownloadLink`.

**`playbackUrl` and `password` are the two you must carry into the note** — not
`recordingDownloadLink`, which is one of the temporary links and will be dead by the time
anyone reads the note. `playbackUrl` is the `cisco.webex.com/.../ldr.php?RCID=…` form, the same
shape a shared recording arrives as by email.

Download the transcript to a real path — not `/tmp`, which gets swept:
```bash
mkdir -p ~/claude-memory/transcripts
curl -sL "<transcriptDownloadLink>" -o ~/claude-memory/transcripts/<slug>-YYYYMMDD.vtt
```

The result is WebVTT with **real speaker names** in each cue header:
```
1 "Einar Nilsen-Nygaard" (3539300608)
00:00:00.000 --> 00:00:17.813
Text of the first cue...
```
Parse cue headers for the speaker, the first timestamp for the offset, and merge consecutive
cues from the same speaker into one turn.

**If `transcriptDownloadLink` is absent**, transcription was off for that call. Say so and offer
the browser path — the Webex AI summary may still exist on the playback page even when no
transcript file does. Don't silently fall through.

Then **skip to step 6.** Chapters and the AI summary are browser-only; note their absence
rather than leaving blanks that read like the call had none.

⚠️ Two things the transcript will do that look like content but aren't:
- **Webex profanity-masks with `*******`.** Leave the mask; don't reconstruct the word.
- **Acronyms get auto-corrected into nonsense.** Confirmed corruptions: `ICC` → "International
  Criminal Court", `TEAP` → "teep", `ISE` → "ICE". Correct these silently in any summary you
  write. If a **codename** is garbled inconsistently across cues, flag it as unconfirmed and ask
  — don't pick whichever spelling appeared most. ("Gangplank" arrived as *gang blank*,
  *Ganglank*, and *gang Black* in one transcript.)

### 2. Navigate to the recording

*(Shared recordings only — skip if step 1a already got the transcript.)*

1. Check `mcp__chrome-devtools__list_pages` to confirm browser is connected
2. Navigate to the recording URL via `mcp__chrome-devtools__navigate_page`
3. Take a snapshot to check current state

### 3. Enter password (if required)

1. If snapshot shows a password prompt:
   - Find the password textbox element
   - Fill it with `mcp__chrome-devtools__fill`
   - Click OK or press Enter
   - Wait for page to load (take snapshot to confirm)
2. If snapshot shows a login page (SSO):
   - Tell the user: "Please log in manually in the Chrome window, then say 'continue' when you're on the recording page."

### 4. Handle cookie consent

If a cookie banner appears, click "Accept" to dismiss it.

### 5. Extract content

*(Shared recordings only.)* Once on the recording playback page, extract in this order:

**a. Chapters** (from the chapters panel):
- Look for chapter list items in the snapshot
- Extract: chapter number, timestamp, title

**b. Summary** (from the Summary tab):
- Click the Summary tab if not already selected
- Extract: Notes section, Action items section

**c. Transcript** — **required, not optional.**

> **Do this first — don't scrape the panel.** When the playback page loads, the player itself
> fetches the complete transcript as a real WebVTT file from a download servlet. Capture that
> request and `curl` it; you get the whole thing in one shot, correctly formatted, with speaker
> names and timestamps, and no virtualized-list problems.
>
> 1. After the password is accepted and the player has loaded, list network requests filtered
>    to `transcript\.txt` (Playwright: `browser_network_requests`; chrome-devtools: the
>    equivalent network list).
> 2. You're looking for one `200` to:
>    `https://nta1wss.webex.com/nbr/MultiThreadDownloadServlet/transcript.txt?siteid=…&ticket=…&recordingViewerInfoToken=…`
> 3. `curl -sL "<that exact URL>" -o ~/claude-memory/transcripts/<slug>-YYYYMMDD.vtt`
>
> The URL is self-authenticating — the `ticket` and `recordingViewerInfoToken` are embedded, so
> plain `curl` works with no cookies or headers. **It is time-limited: download it in the same
> pass, and don't save it for later.** Quote the whole URL in single quotes; it contains `&`
> and percent-encoded `+` and `=`.
>
> Verify before trusting it: the file should start with `WEBVTT`, and its **last timestamp
> should land near the recording's duration**. Speech ending a few minutes early is normal
> (silence at the end); ending at half the duration means a truncated download.
>
> The in-page API paths under `/recordingservice/api/v1/…` do **not** work from the page
> context — they fail CORS. Don't bother with them.

*Fallback only if no `transcript.txt` request appears* (transcription genuinely off, or an
older recording) — scrape the Transcript tab:
- Click the Transcript tab
- The transcript will be in the snapshot as StaticText elements
- The panel is virtualized: a single snapshot gives you only what's rendered. **Scroll to the
  end and keep snapshotting until the last timestamp stops advancing.** A transcript that ends
  well before the recording's duration is a truncated scrape, not a short meeting — check the
  last timestamp against `durationSeconds` before you believe it.
- Parse into structured format: `[timestamp] Speaker: text`
- Group by speaker turns
- **Write it to disk** so the note's `**Transcript:**` line has a real target and the next
  session can re-read it without a browser:
  ```bash
  mkdir -p ~/claude-memory/transcripts
  # save the parsed turns as <slug>-YYYYMMDD.txt (browser path yields text, not VTT)
  ```
- Then verify: the file exists and is non-trivially sized. A 0-byte or few-hundred-byte file
  from a 45-minute call means the scrape failed — say so rather than saving it.

### 5b. Check the detail block before writing anything

A one-line gate, run **before** you save the note — this is cheaper than a backfill pass across
every note that already exists:

1. Do you have a playback link? (`playbackUrl`, or the `ldr.php` href from the email.)
2. Do you have the recording password — the one beside the topic, not the invite's join password?
3. If the recording came from the API, do you have its `id` for the `**Recording ID:**` line? If
   it came from the browser, is the 32-hex string labelled `**RCID:**` instead?

If (1) or (2) is missing, get it now while the source is open: re-read the API detail record, or
re-open the email. If it genuinely can't be recovered, say what you searched on the line itself
— "searched the API, mail through <date>, and the active Webex spaces" — so the next person
doesn't repeat the hunt. Do not save a note with the line absent.

### 6. Assign projects

Before saving, decide which of the user's workboard projects this call is about. Read
`~/claude-memory/workboard.md` and use the project names exactly as they appear
there.

This is a judgment call, not a keyword match. You've just read the transcript — you know what
the call was actually about. Project names share generic tokens (*identity, fabric, CUI, data,
access, Duo*), so matching on words mis-files almost everything.

- **A call can serve several projects.** List every one it genuinely advances or blocks. In
  Hanuman Hub the call appears under each, so a missing one hides it from that project's view.
- **Only projects the call actually moved.** A passing mention in someone's status round-up is
  not an association. If it wasn't discussed or decided, leave it off.
- **If nothing fits, write no projects.** An empty list is honest; a wrong one is worse than
  none because it puts the call in a view where it doesn't belong.
- Names must match the workboard verbatim. The Hub flags names it can't resolve with a dashed
  chip, but a typo means the call never shows under the real project.

**A placeholder invite title is not a record of who attended.** Read the speaker names in the
transcript before describing a call — a meeting titled for three people may have had two, and
the difference often decides whether a follow-up is still open.

Show the user the assignments before writing them — one line, e.g. "Projects: Alpha, Beta."
They may add or remove one.

### 7. Return structured output

Return the content in this format:

```markdown
# Webex Recording: <title>
**Date**: <extracted from title or URL>
**Duration**: <if available>
**Recording URL**: `<playbackUrl, or the ldr.php link from the email>`
**Password**: `<password>`  ← or `none` if the recording has none; never omit the line

## Chapters
1. [0:00] Chapter title
2. [MM:SS] Chapter title
...

## AI Summary
<notes from Webex AI>

## Action Items
<action items from Webex AI>

## Transcript
[0:00] Speaker Name: text
[0:15] Speaker Name: text
...
```

### 8. Save options

After returning the content, ask:
> "Where do you want to save this? Options:
> 1. Recording note (`memory/recording-<slug>-YYYY-MM-DD.md`)
> 2. Recording note + update CII Product Pulse (if CII-related)
> 3. Just show me the content (don't save)
> 4. Custom location"

If the user specified a save location in arguments, use that directly.

**The recording note.** Save to
`~/claude-memory/recording-<slug>-YYYY-MM-DD.md`. The filename carries the date and
any index reads it from there, so the `-YYYY-MM-DD` suffix is not optional. `<slug>` is short
and kebab-case — the people or the topic, not the full title.

```markdown
---
name: recording-<slug>-YYYY-MM-DD
description: <one line: who, when, and the three or four things that actually came out of it>
projects:
  - <Workboard project name>
  - <Workboard project name>
metadata:
  type: reference
---

# Recording — <title>

**Duration:** <N> min · **Host:** <host, if known> · **Date:** YYYY-MM-DD
**Recording URL:** `<playbackUrl for owned, ldr.php link for shared>`
**Password:** `<password>`
**Recording ID:** `<id>`   ← owned only; this is what re-fetches the link if it's ever lost
**Transcript:** `<path to the VTT or TXT on disk, if one was saved>`

<the content from step 7>
```

**The detail block above the content is the part to get right** — it's what makes the note
usable six weeks later. Keep the field order and the exact labels; several notes predate this
and use `**Playback:**` or fold the password into a parenthetical, which is why the labels are
spelled out here.

- `description` is what the Hub list shows under the title — it's the line the user reads to
  decide whether to open the call. Lead with the outcomes, not the agenda.
- Omit the `projects:` key entirely when step 6 found nothing. Don't write an empty list.
- `**Recording URL:**` and `**Password:**` are **not** optional and do not depend on the source.
  If either is genuinely missing, write what's true on the line (`none`, or "no playback link —
  recording deleted") rather than deleting it. Contrast with `**Transcript:**` below, which is a
  pointer to a local file and so must go when there's no file.
- Drop the `**Transcript:**` line if no transcript file was saved. The Hub marks the rows that
  have one, so a line pointing at a file that isn't there is a lie about what's on disk.
- Then add the one-line pointer to `MEMORY.md` under `## Recordings & Meeting Notes`.

## Error Handling

- **Webex API 401**: Refresh the token as `/webex-search` does, retry once. If refresh also
  fails, say the token needs manual re-auth — don't fall back to the browser silently,
  because that turns a 30-second fix into a scraping session.
- **Webex API 403**: The token lost the recordings scopes. Report the scope list rather than
  guessing at the cause.
- **Discovery returns nothing**: Say so, and give the date of the most recent owned recording
  as proof the query ran. An empty window and a broken query look identical otherwise.
- **`transcriptDownloadLink` absent**: Transcription was off for that call. Offer the browser
  path for the AI summary; don't report an empty transcript as an empty call.
- **`temporaryDirectDownloadLinks` expired**: Re-fetch the detail record. Never cache these —
  and never put one in a note. `playbackUrl` is the durable link; that's the one the note gets.
- **No link or password to hand at write time**: Recover it before saving, don't skip it.
  Owned — re-fetch `https://webexapis.com/v1/recordings/<id>` and read `playbackUrl` and
  `password`. Shared — re-read the source email by message ID. If the recording ID and the
  email are both gone, say on the line that the link couldn't be recovered; don't leave the
  reader to guess whether one exists.
- **Chrome not running**: Only relevant for shared recordings. **Stop and tell the user to
  launch Chrome** with the debug port command above, then wait. Do not proceed with the
  email's AI summary in place of the transcript, and do not quietly finish the owned
  recordings and call the run done — name every recording still missing its transcript.
- **MCP not configured**: Tell the user to add `chrome-devtools` to `~/.mcp.json`
- **Password incorrect**: Show error and ask for correct password
- **SSO required**: Prompt user to log in manually
- **Recording not found**: If email search returns no results, ask for a direct URL

## Tips

- **Prefer the API path whenever the call is the user's own.** It needs no browser, no SSO, and
  no password entry, and it leaves a real `.vtt` on disk for the note's `**Transcript:**` line.
- For recurring recordings (like weekly demos), `since 7d` on a Friday is usually a better
  habit than a cron job — the pick step wants a human.
- Transcripts can be very large — for the structured output, consider
  summarizing rather than including the full transcript unless requested.
  Summarize *from the transcript you downloaded*; that is not the same as
  summarizing from Webex's summary.
- The Webex AI summary and chapters are a useful cross-check on your own reading.
  They are **not** a substitute for the transcript — see the hard rule in Steps.
- Discovery mode is read-only until the user picks something. Running it to look around costs
  nothing and writes nothing.
