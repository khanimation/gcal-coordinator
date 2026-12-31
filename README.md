# GCal Coordinator (`gcal-coordinator`)

A portable, **zero-PII** AI agent skill for Google Calendar with 1-minute first-run onboarding.

Install the skill once, answer 5 quick questions, and let your agent handle scheduling, conflict checks, auto-invite groups, and Google Maps addresses — while keeping every personal email and rule strictly local on your own machine.

![GCal Coordinator — Left-to-Right Architecture](./assets/gcal-coordinator-diagram.png)

## Why This Skill Exists

Most personal calendar skills hardcode real family emails, school names, timezones, and addresses directly inside `SKILL.md`. That makes them impossible to share publicly or even hand to your spouse or teammates without rewriting the file.

`gcal-coordinator` separates the **reusable coordination engine** (public, zero PII) from **your personal rules** (saved locally at `~/.config/gcal-coordinator/profile.yaml` with `chmod 600` permissions).

### What It Does Really Well
- **Zero PII in the skill repo:** No hardcoded emails, names, schools, or addresses. Safe to clone, fork, or share with family and teammates.
- **5-question first-run onboarding:** Auto-detects your Google Calendar timezone, then asks for optional always-invite people (partner/assistant), keyword-triggered invite groups (kids, school, sports, projects), saved place shortcuts, and your scheduling defaults.
- **Rule 0 (Google Calendar Only):** Never silently falls back to Apple Calendar, `.ics` attachments, or fake `action=TEMPLATE` links. If Google Calendar isn't connected, it fails loud and tells you how to reconnect.
- **Smart guardrails:** Checks your day and guest free/busy before booking, merges & deduplicates invitees, expands nicknames to full Google Maps addresses, includes a solo escape hatch (*"just for me"*), and always confirms before deleting.
- **Cross-agent native:** Auto-detects **Antigravity's Google Calendar plugin (`gcalendar` CLI)** first, and seamlessly supports **Claude Code / Codex** via Google Calendar MCP or CLI.

---

## Install in Antigravity (60 Seconds)

### 1. Connect Google Calendar
In Antigravity, open the **Marketplace / Plugins Manager**, install the official **Google Calendar** plugin, and click **Sign in**.

### 2. Install the Skill (One Command)
```bash
git clone https://github.com/khanimation/gcal-coordinator.git ~/.gemini/config/skills/gcal-coordinator
```

*(Prefer a workspace-only install? Clone it into `.agents/skills/gcal-coordinator` inside your project instead.)*

### 3. Run First-Time Setup
Open any Antigravity chat and say:

> **"Set up my gcal coordinator"**

or jump straight in with a real request:

> **"Add soccer Saturday 10am at the field to my calendar"**

You'll be prompted with 5 quick questions:
1. **Calendar & Timezone** *(auto-detected — just confirm)*
2. **Always-Invite People** *(optional — spouse, partner, assistant)*
3. **Keyword Invite Groups** *(optional — e.g., kids' names, school, team, project → emails)*
4. **Saved Place Shortcuts** *(optional — e.g., `"soccer field"` → full Maps address)*
5. **Scheduling Defaults** *(default duration, conflict check, email notifications, confirm-before-write)*

Your answers save privately to `~/.config/gcal-coordinator/profile.yaml`. Update anytime by saying *"update my calendar rules"* or *"show my calendar settings"*.

---

## Install in Claude Code / Codex / Other Agents

```bash
# Claude Code
git clone https://github.com/khanimation/gcal-coordinator.git ~/.claude/skills/gcal-coordinator

# Cross-runtime (~/.agents/skills)
git clone https://github.com/khanimation/gcal-coordinator.git ~/.agents/skills/gcal-coordinator
```

Make sure a Google Calendar MCP server or CLI is connected.

---

## Example Prompts After Setup

- *"What's on my calendar this week?"*
- *"Put soccer practice Saturday 10am–12pm at the soccer field on my calendar"*
- *"Remind me about the dentist Friday at 2pm"*
- *"Find a 30-minute slot with Alex tomorrow afternoon"*
- *"Move my Wednesday meeting to Thursday at 3pm"*
- *"Block Friday 1–3pm for deep work, just for me"*
- *"Cancel my appointment tomorrow"*
- *"Add a keyword group for work projects"*

## Repository Structure

```text
gcal-coordinator/
├── SKILL.md                           # Main agent skill instructions
├── references/
│   └── onboarding-schema.md           # Local profile.yaml schema (generic examples only)
├── assets/
│   ├── diagram.html                   # Standalone left-to-right SVG architecture diagram
│   └── gcal-coordinator-diagram.png   # High-res diagram preview
├── README.md
└── LICENSE
```

## Privacy & Data Handling

- **Zero PII in this repository:** All example emails, names, and addresses in this repo are synthetic placeholders (`@example.com`, `Springfield, IL`).
- **Local-only personal config:** Your onboarding answers are written exclusively to `~/.config/gcal-coordinator/profile.yaml` (`chmod 600`) on your own machine, outside this skill folder.
- **No telemetry or third-party servers:** This skill contains only Markdown instructions and runs entirely through your own local AI agent and your own authorized Google Calendar connection.

## License

MIT
