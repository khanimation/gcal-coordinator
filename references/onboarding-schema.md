# Local Profile Schema (`~/.config/gcal-coordinator/profile.yaml`)

This file is created on each user's own machine during first-run onboarding.
**Never store personal emails, names, or addresses inside the skill directory.**

## Schema

```yaml
version: 1

# User's primary calendar and IANA timezone
calendar_id: primary
timezone: America/New_York

# Emails automatically invited to every created event (unless user specifies solo/private)
always_invite:
  - name: Alex
    email: partner@example.com

# Keyword-triggered invitee groups (case-insensitive match on title, description, location, or message)
invite_groups:
  - id: kids-activities
    label: Kids & School
    keywords:
      - sam
      - riley
      - lincoln elementary
      - soccer
    emails:
      - kid1@example.com
      - kid2@example.com
  - id: work-project
    label: Project Apollo
    keywords:
      - apollo
      - sprint review
    emails:
      - teammate@example.com

# Optional nicknames expanded to full Google Maps-compatible addresses
saved_places:
  soccer field: "500 Park Ave, Springfield, IL 62701"
  office: "123 Main St, Suite 400, Springfield, IL 62701"

# Scheduling behavior defaults
defaults:
  duration_minutes: 60
  check_conflicts: true
  send_updates: all           # "all" (email guests) or "none" (silent)
  confirm_before_write: true  # true = preview & confirm when guests are invited; false = create immediately if no conflict
  format_addresses: true      # expand/format physical locations as Google Maps-compatible addresses
```

## Notes for the Agent

- If a user opts out of `always_invite`, `invite_groups`, or `saved_places`,
  store empty lists (`[]`) or an empty map (`{}`).
- Always set `chmod 600 ~/.config/gcal-coordinator/profile.yaml` on macOS/Linux
  after writing.
- When updating the profile later, preserve existing entries unless the user
  explicitly asks to remove or reset them.
