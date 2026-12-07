# Course → Markdown with Claude + Playwright MCP

A small workspace that lets a Claude agent (Claude Code / Claude desktop Code tab) drive a real
browser through the [Playwright MCP server](https://github.com/microsoft/playwright-mcp), walk
through a slide-based online course, and write every slide's content (text, bullets, images) into a
Markdown file.

## Project layout

| Path | Purpose |
|------|---------|
| `.mcp.json` | Registers the `playwright` MCP server for this project (`npx @playwright/mcp@0.0.86`, pinned; bump it to upgrade). |
| `.claude/settings.json` | Enables the project MCP server and pre-approves its tools and writes to `output/`. |
| `.claude/commands/extract-course.md` | `/extract-course <url>` slash command with the step-by-step extraction workflow. |
| `CLAUDE.md` | Rules the agent follows: how to browse, handle logins/iframes, and format the Markdown. |
| `output/` | Generated courses go here (`output/<course-slug>/course.md` + `images/`). Tracked in git. |
| `timesheets/` | Weekly PMDB Blue time-entry CSVs generated from your calendar. Git-ignored (personal data). |
| `solvo-time-tracking/` | Prompt and notes for logging the week's hours in Solvo's OneSource portal from that CSV. |

## Prerequisites

1. **Node.js 18+** (provides `npx`, which launches the MCP server):
   ```powershell
   winget install OpenJS.NodeJS.LTS
   ```
   Restart the terminal / Claude app afterwards so `npx` is on the PATH.
2. **Google Chrome with the Playwright extension.** The server runs with `--extension --browser chrome`,
   so instead of launching its own browser it attaches to **your already-open Chrome window**, with
   your existing tabs, cookies and logins. (To use Edge instead, set `--browser msedge` and first turn
   on **Allow extensions from other stores** in `edge://extensions`.)
   1. Install the **Playwright Extension** from the Chrome Web Store:
      <https://chromewebstore.google.com/detail/playwright-extension/mmlmfjhmonkocbjadbfplnigmagldckm>
   2. Pin it to the toolbar so you can see when it's connected.

   The tabs the agent controls are grouped in a tab group named **Claude**; your other tabs are
   left alone. The first time the agent connects, the extension asks you to approve the
   connection — click **Allow** (or choose which tab to share).

## Setup

1. Open this folder in Claude Code (or the Code tab of the Claude desktop app).
2. The first time, approve the `playwright` project MCP server when prompted.
3. Check it is connected: run `claude mcp list` in a terminal, or type `/mcp` in Claude Code.

## Usage

Use the slash command:

```
/extract-course https://example.com/my-course
```

or just ask in plain words:

> Use Playwright MCP Server to open the browser, navigate to https://example.com/my-course,
> navigate through the course and make a markdown file writing the content of all the slides.

Keep Chrome open while it runs. The agent works in your Chrome window, steps through each slide, and writes
`output/<course-slug>/course.md` (with images in `output/<course-slug>/images/`).

### Courses that need a login

Because the agent uses your own Chrome session, just sign in to the course in Chrome beforehand (or
when the agent pauses at a login page and asks you to), then tell it to continue.

## Weekly timesheet (every Friday)

Generates the PMDB Blue CSV import file for the week from your Outlook calendar, using the rules in
[`output/engineering-timekeeping-2024/time-entry-course.md`](output/engineering-timekeeping-2024/time-entry-course.md).
Needs the **Microsoft 365** connector enabled in Claude, Chrome open, and the VPN on (PMDB Blue at
`pmdatabase.kldiscovery.com` times out without it). The agent generates and validates the file, then
imports it in PMDB Blue (**Software Development → CSV Import**). It never submits the week:
timesheets auto-submit Monday 4:00 PM UTC.

Copy and paste this prompt on Friday after work:

````text
Generate my PMDB Blue timesheet CSV for this week (Monday–Friday of the week that ends today).

Source and rules
- Follow the time-entry rules in output/engineering-timekeeping-2024/time-entry-course.md.
- Read my calendar with the Microsoft 365 connector for Monday 00:00 to Saturday 00:00 local time.
  Read every result page; the connector returns times in UTC.

My schedule
- Time zone: Mexico City (UTC-6). Convert every event from UTC before allocating it.
- Workday: Monday–Friday, 8:00 AM–4:00 PM local = 8.0 hours per day, 40 hours per week.

Allocation decisions
- Count tentative/accepted events as attended. Skip cancelled and declined events, and events I'm
  marked "free" for. Clip events to 8:00–4:00; ignore anything entirely outside it.
- If two events overlap, count the overlapping time only once (the earlier-starting event keeps it).
- I'm still onboarding. My manager's guidance: onboarding time is General Admin, not Nebula -
  Application Development, until I work on specific Nebula items (a feature or bug). Even local
  setup is General Admin because it isn't tied to a specific feature or bug. So, using these PMDB
  projects:
  - Everything I work on, plus every meeting I attend → "General Admin". That includes:
    - onboarding sessions, trainings, courses and local setup;
    - Platform Daily, Platform Refinement, Platform Demo, Iteration Kickoff, AI Review /
      technical check-ins and other team meetings;
    - manager 1:1s and department/company meetings;
    - all remaining unscheduled 8:00–4:00 time.
  - Company holidays (Thanksgiving included), vacation, sick or out-of-office days → "PTO" (8.0 h
    for a full day off), description = the holiday or reason (e.g. "Thanksgiving"). A company
    holiday is PTO, not General Admin. If a US/company holiday falls on a workday but my calendar
    has no out-of-office event, ask me whether I worked it.
  - Only when I tell you I worked on a specific Nebula feature or bug does that time go to
    "Nebula - Application Development". Ask me if you're unsure, and ask before using any other
    project name.

CSV format (PMDB Blue "Timesheet Example")
- Columns exactly: User,Date,Project,Hours,Description
- User: my name exactly as PMDB Blue shows it in the top bar, written "Last, First".
- Date: M/D/YYYY. Hours: decimals in 0.1 increments.
- Project: exact PMDB dropdown name without curly braces. Before writing, open PMDB Blue in Chrome
  with Playwright at https://pmdatabase.kldiscovery.com/Login.aspx. If it shows the login form, stop
  and ask me to sign in myself. If it times out, ask me to turn on the VPN. Go to
  /Development/TimeSheet.aspx and confirm the names exist in the hidden input
  #MainContent_MainContent_Projects. Its value is an HTML list of <option>{Name}</option>.
  Don't save or submit anything there.
- ONE row per project per day. Don't split a day into separate rows for the daily, refinement and
  so on. Put everything in that day's bucket in a single entry and list the items in the
  description:
  - "Onboarding process" first, if there was unscheduled time;
  - then each event title as-is, in time order;
  - separated by ", " and each title listed once.
  - Example: "Onboarding process, Platform Refinement, Platform Daily, Bernardo Onboarding".
  - Never append notes or qualifiers in parentheses.
- Quote fields that contain commas. No extra columns.

Validation (must all pass before saving)
- Every workday is covered from 8:00 to 4:00 with no gaps or overlaps and totals exactly 8.0 h.
- The week totals 40.0 h. Every project name is in the PMDB list.

Output
- Save to timesheets/timesheet-<Monday YYYY-MM-DD>.csv (git-ignored; don't commit it).
- Show me a per-day timeline in local time, a per-day/per-project hours table, and any
  assumptions (tentative meetings, unclear classifications, skipped events, possible holidays).
- If anything needed my answer (an unclear event, a possible holiday, a new project), stop here and
  import only after I reply.

Import into PMDB Blue (after validation passes)
- Check the user name: PMDB's top bar shows "First Last" (e.g. "Bernando Mondragon"). It must
  match the CSV's "Last, First".
- Check for duplicates: open /Development/TimeSheet.aspx?weekStart=<Monday M/D/YYYY>. If any day of
  the week already has hours, don't import. Tell me what's there instead.
- Open /Development/TimeEntriesImport.aspx. The Playwright Chrome extension blocks file uploads
  ("Not allowed"), so don't use the file chooser. Attach the CSV from inside the page instead: read
  the saved file's exact text, then in the page create a File from it named like the saved file, put
  it in a DataTransfer, and assign that to the input's files:
    const inp = document.getElementById('MainContent_MainContent_fileUpload');
    const dt = new DataTransfer();
    dt.items.add(new File([csvText], 'timesheet-<Monday>.csv', { type: 'text/csv' }));
    inp.files = dt.files;
  Then click "Import" once.
- The page must say "Import Result: Imported" and list one row per CSV row. If it shows an error,
  report it and don't retry with a changed file without asking me.
- Verify: re-open the week in Time Sheet. Each workday must show its hours, and the footer must show
  "40 total hours".
- Never click anything that submits the week, and never edit or delete entries that were already
  there. Timesheets auto-submit Monday 4:00 PM UTC.
````

## Configuration notes

- **Windows:** `npx` is wrapped with `cmd /c` in `.mcp.json`, which is required on native Windows.
  On macOS/Linux, change `"command"` to `"npx"` and drop the `"/c", "npx"` args.
- **Chrome profile:** by default it connects to the last-used Chrome profile that has the extension.
  To pick one, add `"--profile-dir-name", "Profile 1"` to the args.
- **Separate browser instead:** to have Playwright launch its own Chrome window (with a saved profile
  instead of your session), replace `"--extension"` in `.mcp.json` with
  `"--user-data-dir", "./playwright-profile"`. Add `"--headless"` to hide that window.
- **Screenshots/traces** from the MCP server are written to `./.playwright-mcp` (git-ignored).
- Generated courses in `output/` are tracked in git.
