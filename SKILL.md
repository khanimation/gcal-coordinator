---
name: gcal-coordinator
description: >-
  Personalizable Google Calendar coordinator for creating, reading, updating,
  deleting, RSVPing, and finding free time on Google Calendar with automatic
  first-run onboarding and local standing rules. Use when the user mentions
  scheduling, calendar, events, meetings, appointments, availability, free
  slots, blocking time, moving or canceling events, or setting up/updating
  their calendar coordinator rules — including casual or voice-dictated phrasing
  like "add to gcal", "put this on my calendar", "what do I have Tuesday",
  "remind me about the dentist Friday at 2", or "set up gcal coordinator".
  Google Calendar only; never fall back to Apple Calendar or .ics files.
---

# Google Calendar Coordinator

A portable, zero-PII Google Calendar skill. On first use, it asks a few quick
questions and saves each user's personal coordination rules locally on their
own machine (`~/.config/gcal-coordinator/profile.yaml`), outside the skill
folder.

---

## Rule 0 — Google Calendar Only (Highest Priority)

**Every calendar event goes directly into Google Calendar via an active Google
Calendar tool. No exceptions.**

### NEVER produce any of these for a calendar request:
- Apple Calendar deep links (`x-apple-calevent://`, `calshow://`, `webcal://`)
- `.ics` / iCalendar files, `data:text/calendar` URIs, or `BEGIN:VCALENDAR` blocks
- "Add to Calendar" HTML buttons or widgets
- Google Calendar **template URLs** (`calendar.google.com/render?action=TEMPLATE`)
  as a substitute for actually creating the event
- Apple Reminders / to-do items for something that is a scheduled event (see Rule 0.1)

### ALWAYS:
- Create or modify the event with a real Google Calendar tool so it actually
  exists in Google Calendar before confirming.
- Treat "calendar", "my calendar", "gcal", "G Cal", "Gee-cal", "my cal", and
  dated "remind me on [date/time]" requests as **Google Calendar**. Never ask
  which calendar app and never fall back to Apple Calendar.

### If Google Calendar is not connected or a tool call fails:
Say so plainly and stop. State:
> "Google Calendar isn't connected right now — the event was not created."

Then explain how to connect it (see Backend Detection below) and offer to retry.
A silent fallback to `.ics` or another calendar app is worse than no event.

---

## Rule 0.1 — Event vs. Reminder Routing

When a request uses the word "remind", route using these signals:

| Signal | Route to |
|---|---|
| Specific date **and** time, duration, location, or attendees | **gcal-coordinator** (Google Calendar) |
| Mentions "calendar", "gcal", "event", "meeting", "appointment", "block", "schedule" | **gcal-coordinator** |
| Explicitly says "Apple Reminders", "reminders list", or a task app | Reminders / tasks skill |
| Open-ended task with no time block ("remind me to return the package") | Reminders / tasks skill |
| Ambiguous dated item ("remind me about the dentist Friday") | **gcal-coordinator** |

When in doubt on a dated item, default to Google Calendar.

---

## Step 1 — Detect the Google Calendar Backend

Use whichever Google Calendar integration is available in the current agent
environment, in this priority order:

1. **Antigravity Google Calendar Plugin CLI (`gcalendar`)**
   - Check with `gcalendar --version`.
   - Use namespaced commands (`gcalendar readonly ...` and `gcalendar mutate ...`).
   - Pass `--json` whenever parsing output or quoting exact times.
   - Follow the `gcalendar` plugin's built-in sign-in and permission prompts if
     authentication or write approval is needed.
2. **Google Calendar MCP Server**
   - Use MCP tools (`list_events`, `get_event`, `create_event`, `update_event`,
     `delete_event`, `suggest_time` / `freebusy`, `respond_to_event`,
     `list_calendars`).
3. **Other Authorized Google Calendar CLI** (e.g., `gog calendar ...`)

If **none** of these are available:
- Do **not** improvise with `.ics` files, web links, or Apple Calendar.
- In Antigravity, tell the user to install and sign in to the official **Google
  Calendar** plugin from the Marketplace, then retry.
- In other environments, tell the user to connect a Google Calendar MCP server
  or CLI, then retry.

---

## Step 2 — Load or Initialize the Local User Profile

Personal rules **never** live inside this skill directory. They are stored
strictly locally at:

```text
~/.config/gcal-coordinator/profile.yaml
```

### On every activation:
1. Check whether `~/.config/gcal-coordinator/profile.yaml` exists.
2. **If it exists:** Read it silently and apply its rules to the user's request.
3. **If it does NOT exist (first run):** Run the Quick Onboarding Interview
   below before creating/modifying any events. (Read-only lookups like "what's
   on my calendar today?" can be answered first, followed by a brief offer to
   run the 1-minute setup.)

### Quick Onboarding Interview (First Run)

Keep onboarding fast, friendly, and conversational — ask all questions in a
single concise message (or structured multiple-choice prompts where helpful) so
the user can finish in under a minute.

Before asking, if the Google Calendar backend is already connected, silently
check the user's primary calendar and timezone (e.g., `gcalendar readonly
working-hours --json` or `list_calendars`) so you can pre-fill Question 1.

Ask the user:

1. **Calendar & Timezone**
   - Confirm the detected default calendar (usually `primary`) and local
     timezone (e.g., `America/New_York`). Ask only if auto-detection failed.
2. **Always-Invite People (Optional)**
   - *"Is there anyone who should automatically be invited to every event you
     create (for example, a spouse, partner, or assistant)? Share their name(s)
     and email(s), or say 'none'."*
3. **Keyword-Triggered Invite Groups (Optional)**
   - *"Should certain people be invited automatically whenever specific keywords
     appear — such as kids' names, a school, a sports team, or a project?
     (Example: `soccer, Lincoln Elementary` → `kid1@example.com,
     partner@example.com`). List any groups, or say 'none'."*
4. **Saved Places / Location Shortcuts (Optional)**
   - *"Any frequent places you want me to recognize by nickname and expand to a
     full Google Maps address? (Example: `soccer field` → `500 Park Ave,
     Springfield, IL 62701`). Optional — say 'none' to skip."*
5. **Scheduling Defaults (Confirm or Adjust)**
   - Default event duration: **60 minutes**
   - Check for scheduling conflicts before creating: **Yes**
   - Send Google Calendar email notifications to guests: **Yes (`all`)** or
     **Silent (`none`)**
   - Confirmation style for events with guests: **Confirm before creating**
     *(recommended)* or **Create automatically if no conflicts**

After the user replies:
1. Create `~/.config/gcal-coordinator/` if needed and write
   `~/.config/gcal-coordinator/profile.yaml` following
   [references/onboarding-schema.md](references/onboarding-schema.md).
2. Restrict file permissions (`chmod 600 ~/.config/gcal-coordinator/profile.yaml`)
   on macOS/Linux.
3. Show a brief plain-English summary of their saved rules and note that they
   can say *"update my calendar rules"* anytime.
4. If the user originally asked for a calendar action when onboarding triggered,
   carry out that action immediately using their newly saved profile.

### Managing Saved Rules Anytime
- **"Show my calendar rules / settings"** → Display the current profile in a
  readable summary.
- **"Add a keyword group / add a saved place / change always-invite / update my
  calendar rules"** → Update `~/.config/gcal-coordinator/profile.yaml` and
  confirm the change.
- **"Reset calendar coordinator"** → Confirm before overwriting, then re-run
  onboarding.

---

## Step 3 — Apply Standing Rules from `profile.yaml`

When creating or updating an event:

1. **Always-Invite (`always_invite`):**
   - Automatically include every email in `always_invite` unless the user
     explicitly opts out for that event (e.g., *"just for me"*, *"solo"*,
     *"private"*, *"don't invite anyone"*).
2. **Keyword-Triggered Groups (`invite_groups`):**
   - Match each group's `keywords` (case-insensitive) against the event title,
     description, location, and the user's message.
   - For every matched group, add all of its `emails` to the invitee list.
3. **Deduplicate Invitees:**
   - Combine explicit invitees + `always_invite` + matched `invite_groups`,
     deduplicating case-insensitively and excluding the user's own calendar email
     if redundant.
4. **Saved Places (`saved_places`):**
   - If the user mentions a saved place alias (case-insensitive), expand it to
     the configured full Google Maps address.

---

## Workflows by Operation

### 1. CREATE an Event

1. **Extract details** from the user's request:
   - Title (required)
   - Date and start time (required — ask if missing)
   - Duration (use `defaults.duration_minutes` from profile if unspecified)
   - Description / notes (optional)
   - Location (optional)
   - Recurrence (optional)
   - Explicit attendees (optional)
2. **Resolve dates & times:**
   - Convert relative phrases ("tomorrow", "next Thursday", "Friday morning")
     into concrete RFC3339 timestamps in `profile.timezone`.
   - For all-day events, remember Google Calendar uses an **exclusive** end date
     (a one-day event on `2026-06-07` has end date `2026-06-08`).
3. **Resolve location** (when mentioned):
   - Expand any match in `profile.saved_places`.
   - Otherwise format as a clear Google Maps-compatible address when known.
   - If the location is vague (e.g., "the usual coffee shop") and not in
     `saved_places`, ask briefly for the address (and offer to save it as a
     shortcut).
   - If no location is mentioned, leave it blank unless the event clearly
     requires one.
4. **Check for conflicts** (when `defaults.check_conflicts` is true):
   - Inspect the user's events for that day (`gcalendar readonly events --date
     YYYY-MM-DD --max 50 --json` or `list_events`).
   - When inviting guests and `freebusy` is available, check guest availability
     too (`gcalendar readonly freebusy ...`).
   - If a conflict exists, surface it clearly and ask how to proceed (create
     anyway, pick another time, or cancel).
5. **Apply standing rules** from `profile.yaml` (`always_invite` and
   `invite_groups`).
6. **Respect confirmation mode:**
   - If `defaults.confirm_before_write` is `true` and the event has guests (or
     any detail was inferred ambiguously), show the planned title, date/time,
     location, and guest list and wait for a quick "yes" before writing.
   - If `defaults.confirm_before_write` is `false` and there are no conflicts,
     create immediately.
7. **Create the event** via the active Google Calendar backend, applying
   `defaults.send_updates` (`all` or `none`).
8. **Confirm** using the Confirmation Format below.

### 2. READ / LIST Events

Fetch events via `gcalendar readonly events` / `readonly today` / `list_events`.
Return a clean summary grouped by day with: event title, time range, duration,
location (if set), and attendees (if relevant).

### 3. FIND AVAILABILITY / SUGGEST TIME SLOTS

Scan open windows using `gcalendar readonly freebusy` / `readonly next-free` /
`readonly events` (or MCP `suggest_time` / `list_events`).
Ask only for missing constraints: duration needed, date range, time-of-day
preference, and any required attendees. Return 2–3 concrete options with day,
date, time, and timezone clearly stated.

### 4. UPDATE / MOVE an Event

1. Locate the event first (`gcalendar readonly search` + `readonly get EVENT_ID`,
   or MCP `list_events` / `get_event`).
2. Confirm which event if more than one matches.
3. Apply the change (`gcalendar mutate update` or MCP `update_event`),
   re-applying standing rules if the title or guests changed.
4. Note for `gcalendar mutate update`: attendee flags merge into existing guests;
   use `--remove-attendee` to remove someone. Follow up with `readonly get
   EVENT_ID` to verify the updated state.
5. Confirm the updated details to the user.

### 5. DELETE / CANCEL an Event

1. Locate the event first and display its title, date, time, and guests.
2. **Always ask for explicit confirmation before deleting** (deletion cannot be
   undone):
   *"Are you sure you want to delete [Event Name] on [Date] at [Time]?"*
3. Delete via `gcalendar mutate delete` (with `--send-updates` if guests should
   be notified) or MCP `delete_event`.
4. Confirm deletion.

### 6. RESPOND TO AN INVITATION (RSVP)

Locate the event and respond (`accept`, `decline`, or `tentative`) via
`gcalendar mutate rsvp` or MCP `respond_to_event`, then confirm.

---

## Natural Language & Voice Dictation

Users often speak casually or dictate from mobile:

| User says | Action |
|---|---|
| "Block Tuesday 3–4pm" | Solo focus/busy block Tue 3–4pm (skip `always_invite` if clearly solo) |
| "Put X on my calendar Friday morning" | Create event Friday 9:00 AM, title X |
| "Add a gcal event for X" | Create event |
| "Remind me about the dentist Friday at 2" | Create Google Calendar event |
| "Move my Wednesday meeting to Thursday" | Find → confirm if ambiguous → update |
| "Cancel my appointment tomorrow" | Find → confirm → delete |
| "Find a 30-min slot this week" | Scan availability → return 2–3 options |
| "What's on my calendar today?" | List today's events |

Infer reasonable defaults from `profile.yaml` rather than over-asking.

---

## Confirmation Format

After any create, update, or delete, confirm concisely and name **Google
Calendar** explicitly:

```text
✅ Created in Google Calendar: "Team Sync"
   📅 Thursday, June 12 · 2:00 PM – 3:00 PM EDT
   📍 123 Main St, Springfield, IL 62701
   👥 Invited: partner@example.com, teammate@example.com
   🔗 <direct Google Calendar event URL returned by the tool, if provided>
```

- Omit 📍 if no location was set, 👥 if no guests were invited, and 🔗 if the
  tool did not return a direct event URL.
- Never generate a synthetic `action=TEMPLATE` link, `.ics` download, or button.

---

## Self-Check Before Responding

Before sending any calendar write response, verify all five:

1. Did I actually call a Google Calendar tool (`gcalendar` or MCP)? Never fake
   creation.
2. Is my output free of `.ics`, `webcal://`, `x-apple-*`, `action=TEMPLATE`, and
   "Add to Calendar" buttons?
3. Does my confirmation explicitly say **"Google Calendar"**?
4. Did I apply the user's `profile.yaml` rules (`always_invite`, `invite_groups`,
   `saved_places`, `timezone`, `send_updates`)?
5. Did I keep all personal data strictly in `~/.config/gcal-coordinator/profile.yaml`
   and never write personal info into the skill folder itself?

---

## Backend Command Quick Reference

| Action | Antigravity `gcalendar` CLI | Google Calendar MCP |
|---|---|---|
| List / today | `gcalendar readonly events --date YYYY-MM-DD --json` / `readonly today --json` | `list_events` |
| Search | `gcalendar readonly search "query" --json` | `list_events` / `search_events` |
| Get one | `gcalendar readonly get EVENT_ID --json` | `get_event` |
| Calendars & TZ | `gcalendar readonly calendars --json` / `readonly working-hours --json` | `list_calendars` |
| Availability | `gcalendar readonly freebusy --email ... --start ... --end ... --json` / `readonly next-free` | `suggest_time` / `freebusy` |
| Create | `gcalendar mutate create --summary ... --start ... --end ... --attendee ... --send-updates all` | `create_event` |
| Recurring | `gcalendar mutate recurring ...` | `create_event` (recurrence) |
| Update | `gcalendar mutate update EVENT_ID ...` | `update_event` |
| Delete | `gcalendar mutate delete EVENT_ID --send-updates all` | `delete_event` |
| RSVP | `gcalendar mutate rsvp EVENT_ID --status accepted\|declined\|tentative` | `respond_to_event` |
