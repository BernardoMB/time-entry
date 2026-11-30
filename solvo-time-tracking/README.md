# Solvo time tracking (OneSource)

Logs each week's hours in Solvo's portal (OneSource by Listo Global) at
<https://app.onesource.listoglobal.com/wrkr/timecards>. It reuses the PMDB Blue timesheet CSV,
which is generated first with the [weekly timesheet prompt](../README.md#weekly-timesheet-every-friday).
The CSV is the only source of truth. Hours and descriptions in OneSource must match it.

## Weekly flow

1. Generate the PMDB Blue timesheet with the Friday prompt in the main README. That writes
   `timesheets/timesheet-<Monday YYYY-MM-DD>.csv`.
2. Then ask: **"Now please log the time for this week in Solvo's portal"** (or similar). The agent
   follows the prompt below.

## Prompt (what the agent does)

````text
Log this week's hours in Solvo's OneSource portal, based on the PMDB Blue timesheet we generated.

Source
- Use timesheets/timesheet-<Monday YYYY-MM-DD>.csv for the week being logged. If it doesn't exist
  yet, generate it first with the Friday timesheet prompt in README.md. Don't re-read the calendar
  for this step.

Browser
- Use the Playwright MCP tools in my Chrome (same rules as CLAUDE.md: work only in tabs you open).
- Go to https://app.onesource.listoglobal.com/wrkr/timecards. If it redirects to /login, stop and
  ask me to sign in myself. Never type my password.

Mapping CSV → OneSource (one OneSource entry per CSV row)
- Company: SLV LLC (pre-filled). Label: No Label. Hour Type: Regular (the only one I can pick).
- Date: the CSV date. Duration: the CSV hours as h + min (8 → 8 h 0 min, 0.5 → 0 h 30 min).
- Description: the CSV description, exactly as written.
- PTO rows (holidays, vacation, sick days): don't log them as hours. Leave that day empty and tell
  me, so I can request it under Time Off if needed.

Steps
1. On Time Tracking → Time Entries, Day view, use "Previous week"/"Next week" to reach the week, and
   click the day's button (e.g. "Mon 23rd").
2. If the day already has entries, don't add duplicates. Compare them with the CSV and tell me about
   any differences instead of editing or deleting them.
3. Otherwise click "Add New Entry", check that the Date field is the right day, fill in Duration and
   Description, and click "Add Entry". The entry goes straight to "Awaiting Review"; there's no
   separate submit step.

Verification
- Re-open each weekday and read its entries. The day buttons show each day's total (e.g. "08:00").
- Report a per-day table (date, duration, description, status) and confirm that the total equals the
  CSV's non-PTO hours.
- Never edit or delete existing entries, or touch Time Off / Payments / Reimbursements, unless I ask.
````

## Portal notes (seen 2026-11-30)

- The entry form ("Add New Entry") has these fields: Company (disabled, SLV LLC), Date (YYYY-MM-DD),
  Label (only "No Label"), Hour Type (disabled, Regular), Duration (hours and minutes spinbuttons)
  and Description (required).
- Pay periods run across weeks (e.g. "Nov 21 - Dec 8, 2026"). Navigate by week, not by pay period.
- Holidays and days off go through the separate **Time Off** page, not through time entries.
