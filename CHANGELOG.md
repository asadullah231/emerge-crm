# Changelog

All notable changes to Emerge CRM. Format loosely follows Keep a Changelog;
versions follow semantic versioning (one minor version per completed milestone).

## v0.53.1 - Funding leads button and clearer task form (2026-12-07)

- Dashboard toolbar gets a Funding leads button next to Outreach
  dashboard, opening the Funding Leads dashboard.
- The task form explains a grey Add button ("Type the task first"),
  shows Adding while saving, and shows the error if a task cannot be
  saved.

## v0.53.0 - Dashboard complete: right numbers, report cards, list dashboards (2026-11-21)

- Key numbers count Submissions and Hires from pipeline stage moves
  (how the team logs them) instead of the share-link and placement
  tables, so they no longer show 6 and 0.
- Waiting on client only counts candidates on jobs that are still open.
- Fill ratio leaves out jobs closed as inactive (stale-role cleanup);
  the card says so.
- Four report cards bring the Reports section onto the dashboard:
  Monthly pacing (hires, submissions and revenue against this month's
  targets), Rejection reasons (last 4 weeks), Daily activity and the
  AM scoreboard. They reuse the report queries, so numbers match.
- Candidates, Job Openings, Clients and Contacts get a List / Dashboard
  switch, each with its own card dashboard and library, saved per user.
- Card numbers open the matching list: companies by status, candidates
  by source or consultant, and jobs by business sector link to the list
  with that filter applied; ranked bars open the record.
- The main dashboard moved to a shared card board component; the
  default layout includes the new cards (layout key main.v3).

## v0.52.1 - Dashboard polish after live review (2026-11-21)

- Every card except Needs attention, Key numbers and Pipeline keeps the
  same height, so full-width chart cards like Team this week draw their
  chart instead of collapsing.
- Card icons show on hover, so card titles are no longer cut off.
- Donut cards keep room for their legend labels.
- Success Rates gauges stack their labels; Response Times labels are
  shorter and no longer truncate.
- The dashboard layout key moved to a new version so everyone gets the
  new packed default layout once.

## v0.52.0 - Dashboard: compact cards on Recharts (2026-11-21)

- Dashboard charts now use Recharts (3.10.1): area and line charts with
  hover tooltips, donuts with a total in the middle, ranked and column
  bar charts. Every chart fills its card, so cards no longer carry empty
  space.
- Cards are a compact, even height; lists scroll inside the card.
- Team this week is a wide card with grouped bars per recruiter and a
  list view showing who hit the shortlist and submission targets.
- Needs attention today uses compact tiles.
- Companies by Open Jobs and Companies by Hires get a graph/list toggle.
- Jobs without Coverage shows one Action menu per job (assign to a
  recruiter or close as on hold, cancelled or inactive).
- The default layout is packed for the four-column grid.

## v0.51.1 - Dashboard cards: live-data fixes (2026-11-21)

- Response Times no longer fails to load.
- Small and wide cards keep a fixed height and scroll inside, so one
  long list no longer stretches the whole row.
- Success Rates counts every closed job (filled, cancelled, inactive,
  declined), including the roles closed as inactive, and the hit ratio
  and time to send CVs now come from pipeline stage moves (Submitted,
  Hired), which is how the team logs them.
- "Placements over Time" and "Companies by Placements" are now "Hires
  over Time" and "Companies by Hires", counted from moves into Hired.
- Jobs by Required Skills and Starts stay in the card library but are
  off the default layout until skills and placement start dates are
  filled in.
- Chart date labels no longer overlap at the right edge.

## v0.51.0 - Dashboard: Bullhorn-style card dashboard (2026-11-21)

- Four-column card grid. Every card has a drag handle, a graph/list
  toggle where it applies, a gear to configure it, refresh and remove.
  Drag a card by its handle to reorder.
- Add card opens a searchable card library grouped by Jobs, Placements,
  Companies, Contacts, Candidates, Team and Activity. The same card can
  be added more than once with different filters.
- Configure card: rename, size (small, wide, full width), user (everyone,
  mine, selected users), date added preset, and card filters for client,
  business sector, job type, required skill and source.
- New cards on live data: Success Rates (fill ratio, hit ratio, historic
  fill ratio), Response Times (days to first candidate, to send CVs, to
  fill, with history), Jobs without Coverage (assign or close from the
  card), Starts calendar, Jobs by Required Skills, Jobs by Age, Jobs by
  Business Sector, Jobs and Placements over Time, Companies by Status,
  Open Jobs, Placements and over Time, Contacts by Consultant and over
  Time, Candidates by Consultant, by Source and over Time.
- Week, month and year switch on every time chart.
- Each person's layout is saved to their account (migration 0043,
  `user_dashboards`), so it follows them across browsers.

## v0.50.0 - Dashboard: customizable card grid (2026-11-21)

- The dashboard is now a grid of cards, modelled on Bullhorn's card
  dashboards. A new Customize button opens a card library grouped by
  Overview, Pipeline, Team, Jobs, Candidates and Activity.
- Each person can add or remove cards and move them up or down; the
  layout is saved in their browser, and Reset layout restores the
  default order.
- All existing sections (attention tiles, team this week, pipeline by
  job, key numbers, funnel, trends, recruiter performance, interviews,
  recents, tasks, activity) are available as cards, and the default
  layout matches the previous page.

## v0.49.0 - Dashboard: BD outreach strip removed (2026-11-19)

- The BD outreach stat strip left the dashboard: those numbers live on
  the outreach dashboard, one click away via the toolbar button.

## v0.48.0 - Role-allocation fixes: paging, grades, feedback dates, interview sub-stages (2026-11-19)

- Connector find_jobs now returns up to 200 jobs per call with an
  offset for paging, so one run can pull every open job.
- Jobs carry a quality grade (A+, A, B, C): editable on the job page,
  settable from Claude with the new set_job_grade tool, and returned
  by find_jobs and get_job (migration 0042).
- find_jobs and get_job return lastClientFeedbackAt per job: the
  newest job note or client-side stage move (interview, offer, hire,
  rejection) on its candidates - no manual upkeep needed.
- Three interview sub-stages in the status dictionary (first stage,
  second stage, finalist); move_candidate_stage takes an optional
  status key and keeps the stage clock honest on within-stage moves.
- The BD Outreach sidebar item is gone: the dashboard's Outreach
  dashboard button and the /bd redirect cover it.
- get_job adds last-7-day submission and interview counts and shows
  each pipeline candidate's status and stage-entry date.

## v0.47.0 - /bd hands off to the outreach dashboard (2026-11-18)

- The in-app /bd overview now redirects straight to the team's
  outreach dashboard, so BD Outreach in the sidebar and the dashboard
  button land in the same place. The module's subpages and data layer
  stay (the dashboard BD strip and the Claude connector read them).

## v0.46.0 - Dashboard: outreach dashboard button (2026-11-18)

- A one-click Outreach dashboard button in the dashboard toolbar opens
  the BD team outreach dashboard in a new tab. Shown only for
  workspaces with the BD Outreach module enabled.

## v0.45.0 - MCP: set job status from Claude (2026-11-17)

- New connector tool set_job_status: change a job to open, on_hold,
  filled, cancelled, declined or inactive from chat - e.g. "move the
  stale roles to closed". Closing statuses stamp the closed date
  (reopening clears it), an optional note records why, and the change
  is audited like the app.
- find_jobs now also accepts the declined status.

## v0.44.0 - Application stage timeline (2026-11-17)

- The application page's History section is now a visual stage
  timeline: every transition with its exact timestamp, who moved it,
  the note, and how many days the application sat in each stage.
- The header answers the daily question directly: a chip for how long
  the application has been in its current stage, and for submitted
  candidates a "Waiting on client feedback for Nd" badge that turns
  red at 3+ days.

## v0.43.0 - shadcn/ui foundation (2026-11-13)

- The app now ships shadcn/ui: Button, Card, Badge and Skeleton
  components (src/components/ui), the cn() utility, lucide-react icons
  and a components.json for adding more with the shadcn CLI. All
  component colors map to the existing EmergeTech brand tokens, so
  light/dark theming carries over unchanged.
- The dashboard is the first adopter: its panels are shadcn Cards and
  the toolbar uses shadcn Buttons with icons.

## v0.42.0 - Dashboard: Superset-style trendlines (2026-11-13)

- The dashboard KPI tiles now carry Superset-style trendlines: a soft
  area sparkline of the last weeks under each big number (active jobs,
  candidates, applications, interviews), with the latest point marked.
- Bigger KPI numbers and Superset-like panel headers (title row with a
  hairline underneath) across the dashboard panels.

## v0.41.0 - MCP: create jobs and clients from Claude (2026-11-13)

- Two new connector tools: create_job (title + client, with optional
  location, JD, owner by email, work mode and salary text - the client
  is matched by name or created on the fly) and create_company.
  Job creation lands in the audit log like the app.

## v0.40.0 - MCP server: manage the CRM from Claude (2026-11-12)

- New MCP endpoint at /api/mcp/&lt;api-key&gt; (streamable HTTP). Connect it
  to Claude as a custom connector and manage the CRM from chat: search
  and view candidates, jobs and clients, create candidates, move
  applications through the pipeline (with rejection reason and
  rejected-by), log notes/calls/meetings, create tasks, and pull the
  today / this-week / month-pacing reports.
- New "mcp" API key scope (Settings &gt; API keys) gates the endpoint;
  stage moves, notes and tasks are recorded as the key's creator, and
  stage changes write the same history, audit and webhooks as the app.

## v0.39.0 - Reports: readable rejection analysis, capped lists (2026-11-08)

- "Why candidates get rejected" is now real analysis instead of a notes
  dump: rejection feedback is cleaned (the "rejected" prefix and
  punctuation-only notes dropped, long notes cut to their first
  sentence), grouped, and shown as a bar chart. The per-recruiter
  breakdown sits behind a "By recruiter" toggle as compact chips.
- "Open jobs with no shortlist yet" shows the 8 longest-waiting jobs
  with a "Show all N" toggle instead of dumping 160+ rows on the page.
- Rejected-list feedback cells clamp to two lines (full text on hover).
- Report cards and tables got a cleaner look: more whitespace, lighter
  uppercase column headers, consistent rounded cards.

## v0.38.0 - Reports: strategic overview with monthly targets (2026-11-08)

- New Reports > Overview tab (and the Reports landing page): the month
  at a glance against targets. Four pace tiles - placements, revenue,
  submissions and BD replies month-to-date vs the monthly target, each
  marked on pace or behind based on how much of the month has passed,
  with a one-line meaning under each number.
- Monthly targets live in Settings > Workspace (placements,
  submissions, revenue, BD replies); leave a field empty to hide that
  target. New workspace columns via migration 0041.
- "More info" expands to a 6-month submissions/placements history,
  this month's per-recruiter table and placements per client.
- Auto-refreshes every 30 seconds while open, same as the dashboard.

## v0.37.0 - Dashboard: morning command center (2026-11-08)

- The dashboard now opens with "Needs attention today": red-flag
  positions (click-through to the pre-filtered position tracker),
  today's interviews, overdue tasks and submissions waiting 3+ days
  on a client response - each tile opens its list right below, and
  every row links to the record.
- "Team this week" bar chart: shortlisted vs submitted per recruiter
  against the 3 / 2 targets, with a link to the full recruiter report.
- BD outreach strip (when the BD module is configured): sent today,
  sent and replies this week, monthly reply rate, linking into /bd.
- Everything that was on the dashboard before (pipeline matrix, KPIs,
  funnel, trends, recents) stays below.

## v0.36.0 - Reporting: clickable tiles scroll to their list (2026-11-08)

- Clicking a stat tile (for example Rejected) now scrolls the page
  straight to the list it opens, so the who-and-why detail with links
  to each candidate is immediately visible instead of appearing
  off-screen further down.
- Stat tiles get a hover highlight so it is obvious they are clickable.
- Same scroll behaviour on the account manager report.

## v0.35.0 - Reporting: scoreboard readability (2026-11-08)

- Recruiter scoreboard now shows the busiest recruiters first and hides
  recruiters with no activity this week behind a "Show N with no
  activity" toggle, with a one-line summary of how many of the team
  logged activity. No more scanning 30 zero rows to find the 5 people
  who worked.
- Account manager scoreboard sorts busiest first too (Unassigned always
  last).

## v0.34.0 - Reporting: visual dashboard pass (2026-11-08)

- Every Reports tab now leads with graphics, AdminLTE-style: colored
  stat tiles (clickable, same lists behind them), bar charts and a
  funnel, so the team reads the week at a glance instead of scanning
  tables. The tables stay below as the detailed view.
- Recruiters: team stat tiles, a "who did what" bar chart per recruiter
  (shortlisted vs submitted) and a Mon-Fri activity bar chart.
- Account managers: stat tiles and a per-AM bar chart (new clients vs
  jobs opened).
- Positions: stat tiles (live, red flags, never submitted, with
  placements) and a days-live distribution chart.
- Management: stat tiles, a submission-cohort pipeline funnel
  (Submitted -> Interview -> Offer -> Placed) and a fill-rate bar.
- Chart colors are a fixed, colorblind-validated palette that works in
  light and dark mode.

## v0.33.0 - Reporting: Monday report emails (RD-5) (2026-11-07)

- New workspace setting "Monday report emails" (Settings > Workspace).
  When on, every Monday morning each recruiter gets a branded
  week-in-review email (their numbers against the 3 shortlisted /
  2 submitted targets) and admins get the team digest: per-recruiter
  table, team totals, new clients / jobs opened / placements, and the
  red-flagged positions list.
- Runs on the existing worker email infrastructure; one send per week
  per workspace, idempotent across restarts.

## v0.32.0 - Reporting: management view (RD-4) (2026-11-07)

- New Management tab in Reports, built for the owner's weekly read:
  activity counts, conversion and speed in one screen.
- Conversion: submission to interview, interview to offer, offer to
  acceptance (cohort-based: follows the candidates from this window),
  and fill rate from closed jobs.
- Speed: opening to first submission, time to fill, and client feedback
  time - the first stage change after a submission counts as the client
  responding, with a count of submissions still waiting.
- Filters: consultant, client and the usual date presets.

## v0.31.0 - Reporting: position tracker (RD-3) (2026-11-07)

- New Positions tab in Reports: one row per live position, longest-running
  first - client, AM, recruiters, days live, shortlisted / submitted /
  rejected / interviews / offers, days since the last submission and the
  last activity date.
- Red flags: 30+ days live without a placement, or 7+ days without a
  submission, highlighted in red with a one-click Red flags filter.
- Filter by account manager; the job title links to the full pipeline.

## v0.30.0 - Reporting: account manager view (RD-2) (2026-11-07)

- Reports now has two tabs: Recruiters and Account managers.
- Account manager scoreboard per AM and team: new clients (with their
  source), jobs opened, terms signed, meetings logged (notes with kind
  Meeting) and placements with revenue.
- Every count opens the list behind it, with links to the records.
- Clients gain a Terms signed date on the record page, editable inline.

## v0.29.0 - Reporting: recruiter view (RD-1) (2026-11-07)

- New Reports page (sidebar): per-recruiter weekly scoreboard against the
  3 shortlisted / 2 submitted targets, with a green/amber/red status per
  recruiter and team totals.
- Every count opens the list behind it (candidate, job, client, who, date);
  counts follow the date the status change happened.
- Shortlist to submission rate for the window and rolling 4 weeks.
- Rejections: click through to the full list with who rejected (client/us)
  and the written feedback; top rejection reasons per recruiter and team
  over the last 4 weeks.
- Daily activity Mon-Fri per recruiter or whole team: candidates added,
  calls and meetings logged, status changes, tasks completed.
- Sourcing health: average days from assignment to first shortlist, weekly
  shortlist trend, and open jobs with no shortlist yet (red at 30+ days).
- Downstream results: of the window's submissions, how many reached
  interview, offer and placement.

## v0.28.0 - Reporting foundation: RD-0 (2026-11-07)

- New Shortlisted stage between Screening and Submitted, everywhere:
  kanban, pipeline view, dashboard funnel and the status dictionary
  (migration 0038). Weekly recruiter KPIs count against it next.
- Rejections now record who rejected: when moving a candidate to
  Rejected, the form asks The client / Us alongside the already
  mandatory reason; bulk paths derive it from the status.
- Clients gain a Source field (referral, outreach, inbound...) on the
  record and the new client form, for the account manager reports.

## v0.27.4 - Simpler filters and a clearer activity grid (2026-11-07)

- The time filter is now one small dropdown instead of a row of pills,
  on both the campaigns page and the Team page.
- The activity grid got easier to read: a date header over every
  column, each row shows the person's name with their mailbox under
  it, bigger squares, and a plain total at the end of the row. It now
  sits below the campaigns so the page reads campaigns first, team
  second.

## v0.27.3 - GitHub-style team activity grid (2026-11-07)

- Who is active is now one familiar picture: a GitHub-style activity
  grid on the campaigns page and the Team page. One row per teammate,
  one square per day for the last 14 days, darker blue = more emails
  sent, a green ring = replies came in that day, plus a small totals
  bar per row. Hover any square for the exact numbers. It replaces the
  teammate chips and the separate bar chart, so there is one visual to
  learn instead of three.

## v0.27.2 - Team page like a cold email tool (2026-11-07)

- The Team page now works like a sending-tool inbox view: a time
  filter (today, yesterday, last 7 days, this month, all time), one
  box per mailbox with sent, replies and reply rate for the chosen
  window plus today against the cap, campaigns this month, and links
  to that person's campaigns and day-by-day numbers.
- A Most active bar graph compares teammates at a glance: bar length
  is emails sent in the window, the green segment is replies.
- Campaign cards on the campaigns page show the reply rate next to
  replies.

## v0.27.1 - BD campaigns page filters (2026-11-07)

- The campaigns page now has time filters (today, yesterday, last 7
  days, this month), a campaign search box, and a teammate strip
  showing each mailbox with campaigns started this month, sent today
  against the cap and replies; clicking a teammate shows only their
  campaigns. Finished campaigns fold into a collapsible section so
  running work stays on top. Filters sit in the URL so a view can be
  shared.

## v0.27.0 - BD Outreach module (2026-11-07)

- New BD Outreach module, switched on per workspace in Settings > Workspace
  and then shown in the sidebar. It brings the team's outreach dashboard
  into the CRM login: campaigns with progress and plain-English skip
  reasons, every email sent with its exact text, replies with what the
  person wrote, today's sending per mailbox, and a Team page with 14-day
  numbers. Start, pause, resume, rename, archive and cancel work from
  here too, and Farming campaigns can upload the signed contract.
  Read-only members can look but not change anything. The data stays in
  the outreach engine's own base (NocoDB) and the engine itself stays in
  n8n; the web container only needs the BD connection variables
  (see .env.production.example). Replaces the separate bd.* dashboard.

## v0.26.21 - Revenue removed from the app (2026-09-18)

- The Revenue sections on the job and client pages are gone for every
  layout, finishing what v0.26.1 started when the Revenue page left the
  nav. The revenue API and data stay intact underneath, so it can come
  back if it is ever needed.

## v0.26.20 - Pre-search report reads everything on the job (2026-09-16)

- The Pre-Search Report now analyses every document attached to the job
  (PDF, Word and text files, up to 8 newest) plus the last 10 job notes,
  alongside the description and client call summary. Client call
  write-ups and spec sheets feed straight into the must-haves, strings
  and tips, and the report shows which sources were analysed.

## v0.26.19 - One-click pre-search report (2026-09-16)

- New Pre-Search Report button on the job page: one click generates the
  full LinkedIn Recruiter boolean pack from the job description and
  client call summary via the workspace AI provider. Summary block,
  keyword strings (full, tight, broad, NOT), title strings, company
  groups with rationale, and practical search tips, rendered with the
  readable note formatting. Copy it or save it as a job note for the
  team.

## v0.26.18 - Pipeline view tops the dashboard (2026-09-09)

- The pipeline view now opens the dashboard; the KPI cards moved below
  it, ahead of the funnel and trends charts.

## v0.26.17 - Pipeline view first on the dashboard (2026-09-09)

- The dashboard's pipeline view (jobs by stage) now sits right under the
  KPI cards; the Recruitment Funnel and Trends charts moved below it.

## v0.26.16 - Applications up top, three sections retired (2026-09-09)

- The Matching, Tags and Communication sections are gone from the
  candidate and job record pages for everyone (the find-matches list
  shortcuts too). Tag filters and bulk tagging on the lists still work.
- Applications now always sits right after the profile: the candidate
  page goes Profile then Applications, and the job page goes Overview
  then Pipeline, in both the full and compact layouts.
- Compact mode now covers the remaining extras: compliance, assigned
  recruiters, sourcing summary and revenue, plus Notes moved up on the
  candidate page.

## v0.26.15 - Workspace-level compact layout (2026-09-09)

- Compact record pages is now a workspace setting: an admin turns it on
  in Settings, Workspace and the whole team gets the trimmed candidate
  and job pages, while admins keep the full layout. Migration 0036 adds
  the workspace compact_layout column.
- The personal checkbox in Settings, Profile stays as an individual
  opt-in for anyone the workspace setting does not cover.

## v0.26.14 - Stronger search everywhere (2026-09-09)

- Search across the whole app is now word-wise: every word you type must
  match somewhere, so full names ("Jane Smith") and combos like
  "engineer berlin" finally work. Applies to the candidates, job
  openings, clients and contacts lists and the Ctrl+K palette.
- More fields are searchable: candidates add phone, mobile, city and
  country; jobs add city, country and industry; contacts add phones and
  the client name; clients add phone. Search box hints updated to match.

## v0.26.13 - Job search covers client names (2026-09-08)

- The Job Openings search now also matches the client (company) name, so
  typing a client like "Prose" finds their jobs. Previously it only
  searched title, JOB id and location even though the Client column is
  right there in the table. Placeholder text updated to say so.

## v0.26.12 - Per-user compact layout (2026-09-08)

- The trimmed candidate and job record pages from v0.26.9 to v0.26.11 are
  now a per-user preference instead of the default. Everyone gets the full
  original layout back (matching, compliance, tags, communication,
  recruiters, sourcing summary and revenue sections restored, and the
  find-matches list shortcuts).
- New "Compact record pages" checkbox in Settings, Profile: turning it on
  hides those sections for that user only and moves Applications and Notes
  up under Profile on the candidate page. Migration 0035 adds the
  compact_layout user column.
- Readable note formatting from v0.26.9 stays on for everyone.

## v0.26.11 - Candidate section order tweak (2026-09-08)

- On the candidate record, Applications now sits below Profile (order:
  Profile, Applications, Notes, then the rest).

## v0.26.10 - Simpler job page (2026-09-08)

- Removed the Assigned recruiters, Matching candidates, Sourcing summary,
  Communication, Revenue and Tags sections from the job record (and the
  find-matches shortcut on the jobs list) to keep the page focused on
  Overview, Attachments, Pipeline, Interviews, Client submissions, Tasks,
  Notes and Timeline.
- The client call summary field now renders with the same readable
  formatting as notes (lists, bold, label prefixes).

## v0.26.9 - Simpler candidate page (2026-09-08)

- The candidate record now leads with what recruiters use most: Applications
  first, then Profile, then Notes, followed by Documents, Experience,
  Education, Tasks and Timeline.
- Removed the Matching jobs, Compliance, Tags and Communication sections
  from the candidate page (and the find-matches shortcut on the list) to
  keep the record focused. Job matching stays available on the job side.
- Notes everywhere now render readable formatting: bullet and numbered
  lists, **bold** text, and bold "Label:" line prefixes, in the notes
  panel and in both list peek drawers. A hint under the editor shows the
  supported formatting.

## v0.26.8 - Task completion notifications (2026-08-31)

- Marking a task done (checkbox or status change) now notifies the person
  who created it: a bell notification plus a branded email with the task
  subject and linked record. Migration 0034 adds the task_completed kind.
  Completing your own task stays quiet.

## v0.26.7 - Candidate owners and newest-first list (2026-08-31)

- The candidates list now opens newest first, sorted by CAND number (ID
  column stays visible), matching the job openings behavior.
- A career-site applicant is now owned by the job's owner automatically;
  every in-app creation path already assigns the creator as owner. Existing
  ownerless candidates were backfilled to the workspace admin.

## v0.26.6 - Task assignment notifications (2026-08-30)

- Assigning a task to a teammate (on create or reassign) now pings them: a
  bell notification showing the task subject that opens the Tasks page, plus
  a branded email with the subject, due date and linked record. Migration
  0033 adds the task_assigned notification kind. Self-assignment stays quiet.

## v0.26.5 - Interviews joins the Tasks hub (2026-08-29)

- The Interviews agenda is now the second tab on the Tasks page (My tasks,
  Interviews, Reports, Activity); /interviews redirects to
  /tasks?tab=interviews and its nav item is gone. Dashboard links follow.

## v0.26.4 - Tasks, Reports and Activity merged (2026-08-29)

- The Tasks page is now the work hub with three tabs: My tasks, Reports and
  Activity. /reports and /activity redirect to /tasks?tab=... and their nav
  items are gone; dashboard links follow.

## v0.26.3 - Clients and Contacts merged (2026-08-29)

- The Contacts list now lives on the Clients page as a second tab, each tab
  keeping its own filters, saved views and bulk actions; /contacts redirects
  to /companies?tab=contacts and the nav item is gone. Contact records are
  untouched.

## v0.26.2 - Reports and Activity merged (2026-08-29)

- The Activity feed now lives on the Reports page as a second tab, keeping one
  minimal reporting surface; /activity redirects to /reports?tab=activity and
  the nav item is gone. The dashboard's "View all" link follows.

## v0.26.1 - Hide the Revenue page (2026-08-29)

- The Revenue page and its nav item are hidden for now (client request);
  /revenue redirects to the dashboard. Revenue data, the API and the per-job
  revenue panel are untouched, so it can come back with a one-line revert.

## v0.26.0 - UX Polish R1 (2026-08-28)

Internal feedback round: fewer clicks from CV to candidate, and cleaner emails.

### Added

- **One-shot CV parsing.** Uploaded CVs now create the candidate automatically
  the moment parsing finishes; only ambiguous results (missing last name or a
  duplicate email) wait in Needs review. A checkbox on the parse page restores
  the old review-first flow.
- **Parse a CV from the job modal.** The "Add a candidate" modal on a job can
  take a CV upload; the candidate is created and dropped straight onto that
  job's pipeline, with live parsing status in the modal.
- **Owner assignment notifications.** Assigning a candidate owner (on create,
  edit, CV confirm or bulk reassign) pings the new owner in the bell.

### Changed

- **Email polish.** Bigger full-width CTA button, larger headings and a
  centered fallback link in all transactional emails.

## v0.25.0 - Candidates: Zoho Feature Parity, bucket 1 (2026-08-27)

Ports the jobs-list polish to the Candidates module, the first slice of the
client's Zoho Recruit Candidates feature inventory (150 features audited
27 Aug). Existing candidate features untouched.

### Added

- **Quick view drawer.** An eye icon on every candidates-list row opens a
  slide-in preview with Details, Skills and Notes tabs, plus an "Open record"
  jump, without leaving the list (Zoho peek panel).
- **Column chooser.** A Columns menu on the candidates list toggles ID, Title,
  Employer, Location, Source, Owner and Added. The layout persists per browser
  and is saved inside saved views.
- **Preset chips.** All / Mine / Recent (30d) / Blocked quick filters above
  the candidates grid, backed by new owner, blocked and created-within list
  filters in the API.
- **Followers.** Follow any candidate; followers get an in-app notification
  when the record is edited. Follower count shows on the button.
- **Duplicate candidate.** A record-page action that copies the profile plus
  education and experience rows under a fresh CAND id (Zoho Clone).
- **Bulk reassign owner and bulk update fields** (source, city, country,
  notice period) on the candidates selection bar (Zoho Mass Transfer /
  Mass Update).
- **Find matches from the list.** A per-row shortcut jumps straight to the
  candidate's matching-jobs section.
- **Print view.** A Print button on the candidate record using the shared
  print stylesheet.
- **Blocked marker.** Blocked candidates show an inline marker on the list.

## v0.24.0 - Job Openings: Zoho Feature Parity (2026-08-21)

Closes the remaining Job Openings gaps from the client's full Zoho Recruit
feature inventory (118 features audited 21 Aug). Existing features untouched.

### Added

- **Quick view drawer.** An eye icon on every jobs-list row opens a slide-in
  preview with Details, Job description and Notes tabs, plus an "Open record"
  jump, without leaving the list (Zoho peek panel).
- **Column chooser.** A Columns menu on the jobs list toggles ID, Client,
  Status, Location, Industry, Positions, Owner, Opened and Target date.
  The layout persists per browser and is saved inside saved views.
- **Industry and Work experience fields** on job openings, end to end:
  create modal, record page, list column, filter dropdown, CSV export,
  CSV import mapping and global search.
- **Assigned recruiters.** Multiple recruiters per job on top of the account
  manager owner (Zoho Assigned Recruiters): chips on the record, add/remove,
  membership-validated, with a recruiter filter in the API.
- **Record lock.** Admin Lock/Unlock on a job (Zoho Lock_Status): a locked job
  rejects edits, status changes, publish/unpublish, delete and bulk updates
  for everyone until unlocked; red badge, banner and a Locked preset chip.
- **Followers.** Follow any job; followers get an in-app notification when the
  job is edited or its status changes. Follower count shows on the button.
- **Note types.** Notes everywhere can be categorized Call / Meeting / Note /
  Other (Zoho Note Type) with a picker in the composer and a chip on display.
- **Activity kinds.** Tasks gain Event and Log-a-call kinds (Zoho To-Dos)
  plus an All / Open / Closed filter on record task lists.
- **Bulk create task and bulk remove tag** on every list's selection bar.
- **Sourcing summary.** Applications-by-source bars on the job record
  (Zoho Sourcing Summary).
- **Find matches from the list.** A per-row shortcut jumps straight to the
  job's matching-candidates section.
- **Print view.** A Print button on the job record with a clean print
  stylesheet (navigation and controls stripped).

## v0.23.0 - Milestone 20: GDPR, Blocklist and Data Tools (2026-08-19)

UK/EU compliance for the agency, closing the Zoho Manage Compliance audit item.

### Added

- **GDPR export.** One click on the candidate record downloads a JSON package
  of everything held on them: profile, education, experience, notes,
  attachments metadata, emails, applications, interviews, submissions, offers,
  status history and the consent log. Exports are audit-logged.
- **Right to erase.** Admin-only hard delete with typed-name confirmation:
  removes the candidate and every child row (applications, interviews,
  submissions, offers, notes, emails, tasks, files, tags). The audit entry
  keeps only the human id, no personal data.
- **Email opt-out.** A flag on the candidate (backfilled from the imported
  Zoho Email_Opt_Out field) that blocks every email send, including mail
  merge, with a clear error. Withdrawing email consent flips it automatically.
- **Blocklist.** A blocked candidate (backfilled from Zoho Is_Blocked) cannot
  be associated to a job, submitted to a client, or apply through the careers
  page. Blocked and opt-out badges show on the candidate header.
- **Consent log.** Per-candidate append-only consent records (data
  processing, email marketing; granted or withdrawn) with actor and note.
- **Retention policy.** Workspace setting (months + auto-delete): the worker
  moves candidates untouched past the retention window with no live
  applications to the trash daily; the 30-day restore window still applies.
- **Workspace data export.** Admin JSON export of all live candidates,
  clients, contacts, jobs and applications, audit-logged.

## v0.22.0 - Milestone 19: Public API, Webhooks and Career Page (2026-08-19)

Opens the platform: programmatic access, event notifications and a public
candidate-acquisition surface (Zoho API / webhooks / Web-to-Candidate parity).

### Added

- **Public REST API at /api/v1.** Bearer API keys with per-key scopes
  (read:candidates, read:jobs, read:applications, write:candidates); list and
  detail endpoints for candidates, jobs and applications plus candidate
  creation. Keys are hashed at rest, shown once, rate limited, revocable, and
  every call runs inside the workspace's row-level security.
- **API keys settings.** Create, scope, revoke and see last-used, under
  Settings, API and webhooks (admin only).
- **Outbound webhooks.** Subscriptions per URL with chosen events
  (application.status_changed, candidate.created, job.created), HMAC-SHA256
  signed deliveries, automatic retries with exponential backoff (5 attempts)
  and a per-subscription delivery log with errors.
- **Public careers page.** Publish/Unpublish on the job record puts an open
  job on /careers/{workspace}; the public page lists published jobs and each
  job has an apply form. Applications land in Screening with
  source=careersite, candidates dedupe by email, and the pipeline shows them
  instantly (Zoho Web-to-Candidate parity). Rate limited, no login.

### Changed

- Candidate source picklist gains "Career site".

## v0.21.0 - Milestone 18: Candidate Matching and Semantic Search (2026-08-19)

"Find candidates for this job" and "find jobs for this candidate" over the real
corpus, closing the Zoho Zia matching audit item.

### Added

- **Matching candidates on the job record.** Every live candidate is scored
  against the job (skills 55, title 25, description mentions 10, location 10)
  and the top 10 show with score badges, matched-skill chips, an In-pipeline
  marker and one-click Associate.
- **AI rank.** One button refines the shortlist through the workspace's own
  LLM (the same bring-your-own-key settings the CV parser uses): each
  candidate gets an AI score and a one-line recruiter-style reason, including
  implied skills the lexical scorer cannot see.
- **Matching jobs on the candidate record:** the same scoring against every
  open job, with Associate.
- **AI search on the candidates list.** The query is expanded into related
  skills, tools and titles (React also finds Next.js and Redux) and candidates
  matching any term are listed with the terms they matched.

## v0.20.0 - Milestone 17c: Hiring Pipeline Tab and Record Depth (2026-08-19)

Third slice of the Job Openings parity sweep, centered on the Hiring Pipeline
view the client walked through on the Zoho call.

### Added

- **Hiring Pipeline tab** on the application record (Zoho parity): stage
  stepper with done/current/pending states and days in stage, a per-status
  timeline with date ranges, durations, actors and the transition comment, a
  pinned Current Status badge, and a one-click "Move to next status" action
  with comment, @mentions and a required rejection reason when the next status
  rejects. A related-lists sidebar shows live counts (Notes, Documents,
  Interviews, Reviews, Client submissions, To-dos, Emails) and jumps straight
  to the matching Overview section.
- **Ratings and reviews** on the application record: 1 to 5 star reviews from
  the recruiter, interviewer or client perspective with comments (new
  `reviews` table, migration 0026); reviewers or admins can delete.
- **Job record depth:** aggregated Interviews list across the job's
  applications with a Schedule action, an email Communication panel on the job
  record, and a Duplicate action that clones a job into a fresh open opening.
- **Interview reminders.** The worker now emails interviewers and the
  organizer once when a scheduled interview starts within the hour
  (`interviews.reminder_sent_at` guards against double sends).

## v0.19.0 - Milestone 17b: Job Openings Views, Bulk Actions and Import (2026-08-19)

Second slice of the Job Openings parity sweep: list power features matching
Zoho's views, mass actions and import.

### Added

- **Preset views.** All / Mine / Recent (30d) / In-progress chips on the jobs
  list, one click each (Zoho preset views parity).
- **More filters.** Owner, client, country, employment type, work mode and a
  hot-only toggle join the status and tag filters; saved views capture all of
  them.
- **Bulk actions.** Change status (with the same close-date rules as single
  edits), reassign owner (Zoho Mass Transfer) and update fields (employment
  type, work mode, hot flag, target date) on any selection up to 500 jobs.
- **Full CSV export.** The Export CSV button now exports the entire filtered
  result set server side (up to 10,000 rows), not just the visible page;
  selection export stays on the bulk bar.
- **CSV import wizard.** New /jobs/import mirrors the candidates importer:
  upload, column auto-mapping, dry-run preview, per-row errors. Client
  companies are resolved by name and can be created on the fly.

### Changed

- **Pipeline board redesign.** Recessed columns with stage dots, elevated
  candidate cards with initials avatars, drag auto-scroll, viewport-fit
  height, thin hover-only scrollbars and polished empty states.

## v0.18.0 - Milestone 17a: Job Openings Parity, Fields & Data Integrity (2026-08-18)

First slice of the Job Openings parity sweep driven by the deep Zoho audit of
18 Aug (vault: "Zoho vs Emerge - Job Openings gap analysis"). Planned
milestones shifted by one: Matching is now M18 / v0.21.0 and v1.0.0 ships at
M22.

### Added

- **Auto close date.** New `jobs.closed_at` (migration 0025) stamped when a
  job enters Filled / Cancelled / Declined and cleared on reopen (Zoho
  `Date_Closed` behaviour). Shown on the job record footer.
- **New job fields end to end:** target date (create modal + record), salary
  period, required skills, structured address (city / province / country /
  postal code), and a hot-job flag with a 🔥 badge on the list and record
  (Zoho `Is_Hot_Job_Opening`).
- **Three new job statuses** matching Zoho's picklist: Waiting for approval,
  Declined, Submitted by client; "Open" is now labelled "In-progress".
- **Trash integrity fix.** Trashing a job now archives its live applications
  with a status-history note (Zoho "Archived from Jobs" parity) instead of
  leaving them active on a dead pipeline.
- **Wider job search.** The command palette now matches jobs on description,
  client call summary, required skills, city, country, client name and owner
  name; job hits show the client as the sublabel.
- **Skill chips.** Candidate Skills and job Required skills render as pill
  chips with a +N expander (Zoho Skill Set look) instead of a comma blob;
  editing stays a textarea. Candidate list search and the command palette now
  match on skills, so searching a skill finds the people who have it.
- **Structured job descriptions.** Migrated one-line JDs render with bold
  section headings (Job Role, Location, Salary, ...) and bulleted Must-haves /
  Requirements; the stored text is untouched and editing opens the raw
  textarea.
- **Kanban usability.** Pipeline columns now stretch to fill the screen (no
  horizontal scrollbar on wide displays) and the board auto-scrolls, both
  sideways and inside a column, while a card is dragged near an edge, so a
  card can travel Screening to Archived in one motion.

## v0.17.0 - Milestone 16: Client Feedback R2, Mention Emails & Stage Comments (2026-08-18)

Mo's second feedback round.

### Added

- Email fan-out for @mentions on any record (notes create/update), in
  addition to the in-app bell.
- Atomic application stage change with an optional inline note (mentions
  supported) and a required rejection reason when moving to Rejected.
- "Move to next stage" widget on the application record page + matching
  modal on kanban drop.
- Rejection reason surfaced on the application header + timeline entry.

## v0.16.0 - Milestone 15: Client Feedback R1, Intake Flow & Job Collaboration (2026-08-17)

First client-feedback round (Mo). Planned milestones shifted by one: Matching is
now M16 / v0.17.0 and v1.0.0 ships at M20.

### Added

- **Parse-to-pipeline flow.** Confirming a parsed CV can now, in the same step,
  associate the candidate with an open job opening (application + entry status +
  history), tag the account manager with an @mention (lands in the notification
  bell) and save the screening call notes as a note on the application.
- **Quick-create client.** A "+ New client" button inside the New job opening
  modal creates the client and selects it in place, without leaving the form.
- **Client call summary on jobs.** New `client_call_summary` column (migration
  0024), captured in the create modal and editable on the job record.
- **Job attachments.** Jobs now carry documents: job description and client
  meeting summary (new `attachment_kind` values) plus other files. Upload from
  the create modal or the job record's new Attachments section; download via
  presigned URL; delete. New `POST /api/jobs/[id]/documents` route.
- **New-job email notification.** Posting a job opening emails every other
  active member the job facts, the client call summary and a deep link. New
  `job-posted` email job + branded template in `@emerge/email`.
- **Zoho-familiar terminology.** Nav and pages now say "Job Openings" and
  "Clients" to match what the team knows from Zoho Recruit.

## v0.15.0 - Milestone 14: Agency Reports & Analytics (2026-08-16)

### Added

- **Reports page** (`/reports`) with six agency KPI reports over the live,
  RLS-scoped pipeline: pipeline funnel + conversion, submissions per sourcer,
  average time in stage, time to first submission, client health, and a recruiter
  leaderboard. Each runs with date / owner / client filters.
- **Per-report CSV export** from the browser, and a **funnel bar visualisation**.
- **Scheduled email delivery.** New `report_schedules` table (migration 0023) +
  a worker sweep that emails a due report as a CSV attachment on a daily / weekly
  / monthly cadence (rides on the M13 email transport). Schedules are managed
  inline on the Reports page (create, pause/resume, delete).
- New server-only **`@emerge/reports`** package holds the aggregate computations
  and scheduling math, shared by the web app and the delivery worker.

> The live `/dashboard` command centre (shipped ahead of schedule in M6-era work)
> already covers the at-a-glance KPI cards; M14 adds the filterable report
> surface, CSV export, and scheduled delivery on top.

## v0.14.0 - Milestone 13: Email Integration (2026-08-16)

### Added

- **Send email from a record.** A Communication panel on candidate, contact,
  application and company records: compose a message, pick a template, and send
  over SMTP/Resend. New `emails` table (migration 0021) logs every message
  (direction, status, subject, body, recipients, provider ids) with a per-record
  thread; the send is queued to the existing email worker and the row is updated
  to sent/failed on delivery.
- **Templates + merge fields.** Per-workspace `email_templates` (managed in
  Settings -> Email templates) with `{{candidate.firstName}}` /
  `{{job.title}}` / `{{company.name}}` style merge fields resolved per record at
  send time, then wrapped in the branded email layout.
- **Mail merge.** From the candidates list bulk bar: pick a template and send it
  personalised to the whole selection; records without an email are skipped and
  reported.
- **Inbound reply capture.** A public `/api/email/inbound` webhook (Resend
  Inbound) threads a reply back onto the originating record via a Reply-To token,
  logs it as an inbound message, marks the original replied, and notifies the
  sender. Full two-way mailbox sync stays post-1.0.

## v0.13.0 - Milestone 12: Offers, Placements & Job Revenue (2026-08-16)

### Added

- **Offers.** Offer lifecycle on an application (migration 0020): draft -> sent
  -> accepted / declined / withdrawn, plus auto-`expired`, with an append-only
  `offer_status_history`. Salary, currency, start date, medium and an optional
  offer-letter body. `offers` router: create, update (draft only), send (with
  expiry), accept, decline, withdraw, get, byApplication. Sending moves the
  application to `offer_made`; accept -> `offer_accepted`; decline/withdraw ->
  the terminal `offer_declined` / `offer_withdrawn` statuses (3 new statuses
  added to the M5 dictionary on the offered/rejected stages).
- **Expiry cron.** A BullMQ scheduler (every 5 min) flags sent offers past their
  expiry as `expired`, writing status history + audit across all workspaces.
- **Placements.** A `placements` record on hire (start date, fee/revenue,
  placed-by, linked offer), one per application; recording it moves the
  application to `hired`. `placements` router: create, forApplication, byJob,
  list, remove.
- **Job revenue.** `job_revenue` target (revenue-per-position) per job. `revenue`
  router: summary (expected vs actual vs missed rolled up per job, per client and
  per account manager), forJob, setTarget, recentPlacements. New `/revenue` page,
  a revenue panel on job + client records, and an offer/placement panel on the
  application with an expiry countdown.

## v0.12.0 - Milestone 11: Interviews & Tasks (lite) (2026-08-16)

### Added

- **Interviews.** Interview records on an application (migration 0019): type
  (screen/L1-L4/client/final), status FSM (scheduled/completed/cancelled/
  no-show), datetime + duration, location/meeting link, and participants (internal
  users + external client contacts). `interviews` router: schedule, get,
  byApplication, mine, update (reschedule bumps the iCal sequence), setStatus.
  Scheduling, rescheduling and cancelling land on the application timeline.
- **ICS invites.** Each interview downloads as a standards-compliant `.ics`
  (importable into Google/Outlook) with organizer + attendees; SMTP delivery
  rides on the email milestone.
- **Feedback scorecards.** One scorecard per interviewer (rating 1-5 +
  recommendation strong-yes/yes/no/strong-no + comments), immutable 15 minutes
  after first submit, aggregated on the application.
- **Tasks (lite).** A minimal task (subject, due date, assignee, status)
  attachable to any record, with overdue highlighting, a per-record task list,
  and a My Tasks view. My Interviews day/week list. Both wired into the nav.

## v0.11.0 - Milestone 10: Client Submissions & Feedback (2026-08-16)

### Added

- **Submissions.** A formal "sent this candidate to the client" record layered
  on the M5 application. New `submissions` table (RLS, migration 0018) with a
  status machine (submitted/approved/rejected/archived), medium, batch id and a
  hashed share token. `submissions` router: create (single or bulk for one job),
  byJob, byClient, forApplication, revoke. Sending moves each application to
  `submitted_to_client` and logs it on the timeline.
- **Submit to client dialog.** From an application or a job: pick the
  candidate(s), add a note and an optional link expiry, and get a tokened share
  link shown once.
- **No-login client review.** A public `/share/[token]` page shows the submitted
  candidate(s) with their CV and an Approve / Reject (with reason) control. The
  verdict writes back to the application (`approved_by_client` /
  `rejected_by_client`), records the client's comment, and notifies the owner.
  Unknown, revoked or expired tokens 404. Public endpoints are rate-limited.
- **Submission logs** on the job, company and application records, with a badge
  for each verdict and a revoke action for still-open links.

## v0.10.0 - Milestone 9: Global Search, Filters, Saved Views & Bulk Actions (2026-08-15)

### Added

- **Global command search.** A Cmd/Ctrl-K palette searches candidates, jobs,
  companies and contacts in parallel (name, email, title, employer, human id,
  domain, industry, location) and jumps to the record. `search` router +
  `CommandPalette`, mounted in the app shell with a header Search button.
- **Tags UI.** `TagEditor` on every candidate/company/contact/job record: add
  existing tags or create one (7-colour palette) and remove them. `TagFilter`
  chip bar on each list narrows to records carrying all selected tags (AND).
  `tagIds` filter on every list router via a `taggedEntityIds` subquery.
- **Bulk select & actions.** `DataTable` gains a selection column (row +
  page). A `bulk` router (softDelete / restore / addTag) acts on the selected
  set, RLS-scoped and audited. `BulkBar` action bar: add tag, delete (restore
  in trash), export CSV, clear.
- **CSV export** of the selected rows, client-side, per-object columns.
- **Saved views & filter builder.** New `saved_views` table (workspace-shared,
  per object type) + RLS + migration 0017. `views` router (list/create/delete)
  and a `ViewsBar` to apply, save and delete named views. A structured field
  filter per object (candidate source, company status, job status, contact
  primary) added to each list router and folded into the saved-view payload.

## v0.9.0 - Milestone 7: Resume Parsing & AI Settings (2026-08-15)

### Added

- **Resume parsing & bulk CV intake.** New `parse_jobs` table (RLS) tracks a CV
  from upload -> parse -> review -> confirm. A `/candidates/parse` page: drag-drop
  bulk upload, a status-tabbed review queue that polls as CVs parse, a review
  modal to edit the parsed fields (with a duplicate-email warning) and confirm to
  create the candidate + education/experience + the CV re-linked as a `cv`
  attachment, and retry/discard triage on failures. Upload route + `parsing`
  router (counts/list/get/confirm/retry/discard) + a BullMQ `parse` worker.
- **Per-workspace, multi-provider AI (bring-your-own-key).** New `@emerge/ai`
  package: provider presets (Anthropic native + OpenAI-compatible covering
  OpenAI, OpenRouter, DeepSeek, Google Gemini, Groq, Mistral, xAI, and any custom
  endpoint), AES-256-GCM secret crypto, a provider-agnostic resume parser (PDFs
  read natively by Anthropic; text via unpdf/mammoth otherwise), and a verify
  (test-connection). New `workspace_ai_settings` table stores each workspace's
  provider + model + **encrypted** key. New **Settings > AI** page + `ai` router
  (providers/get/save/test), admin-only; keys are never returned to the client
  (last 4 only). The parse worker uses each workspace's own key.
- Verified on the real corpus: 5 DACH/EU CVs parsed cleanly via Claude
  (names/titles/emails/education/experience extracted, no invented emails on
  blind CVs). Closes audit gap H6.

### Fixed

- Contain the `/pipeline` board in a bordered card so its stage columns scroll
  inside a box instead of the page.

### Added (earlier in this cycle)

- **Attachment (CV) backfill** for the `@emerge/migration` engine: a live-Zoho
  attachment phase (`zoho.ts` OAuth client + `s3.ts` MinIO putter +
  `attachments.ts`) that resolves each candidate via `external_refs`, lists
  their Zoho attachments, downloads the bytes, uploads them to MinIO under the
  same key convention the CRM serves from, and records an `attachments` row +
  `external_ref` + `import_record`. Idempotent, resumable, dry-run, bounded
  concurrency. New CLI subcommand `attachments`.
- Client-side request rate-gate (`--min-interval`) plus single-flight token
  refresh and retry-on-400 for downloads, after Zoho throttled bursty
  concurrent calls with transient HTTP 400s.

### Data

- Backfilled **1,500 candidate attachments** (CVs) into production MinIO across
  **1,295 of 1,297** candidates (the other 2 have no attachment in Zoho), 0
  failures. Recruiters can now download a candidate's CV from the record.
  Closes audit gap H2. No M1-M5 code changed.

## v0.8.0 - Milestone 8: Zoho Migration & Import Engine (2026-08-14)

Pulled ahead of Milestone 7 Resume Parsing on Asad's direction - the switch-
over risk (1,296 candidates, 762 applications, 1,218 notes to move over) was
judged bigger than the intake risk. Resume Parsing becomes v0.9.0.

### Added

- New `@emerge/migration` package: transformers, validators, importer,
  verifier, rollback and CLI (`emerge-migrate`), all decoupled from the web app
- New tables `external_refs` (idempotent Zoho -> Emerge id map),
  `import_runs`, `import_records` with row-level security in their creation
  migration
- Read-only Zoho snapshot workflow to JSONL under `.migration/snapshot/`
  (gitignored: contains real PII), and a proposed user-map generator
  (`build-user-map` CLI) that collapses many Zoho user ids into one Emerge
  identity per canonical email
- Full field map, per-entity transformer, and value maps for all 30 Zoho
  application statuses (both actual_value and display-value keys), plus job
  status, employment type and candidate source; unknown values preserved as
  `archived / imported_unknown` and reported
- Bulk-insert path (200-row multi-value INSERT chunks + batched external_refs
  and import_records) so 3,500-row imports fit in minutes rather than hours
  over the VPS's ~340 ms RTT
- CLI subcommands: `build-user-map`, `dry-run`, `import`, `rollback`,
  `verify`; the dry-run writes a JSON report with per-entity would-create
  counts, duplicate names, and unmapped statuses
- Docs: [`docs/audit/zoho-data-migration-map.md`](docs/audit/zoho-data-migration-map.md)
  (the API-verified plan) and [`docs/milestones/m08-zoho-migration.md`](docs/milestones/m08-zoho-migration.md)
- Tests: transformers, mention extraction, HTML sanitizer, status maps,
  user-map dedup - all on synthetic fixtures (repo is public; no real PII in
  the repo)

### Notes

- Attachment/CV file migration and historical @mention notifications remain
  gated follow-ups within this milestone; see the m08 spec for scope details
- Zoho stays read-only throughout; the engine only writes to Emerge

## v0.7.0 - Milestone 6: Notes, @Mentions, Timeline & Notifications (2026-08-14)

### Added

- Notes on every record (candidate, job, company, contact, application):
  a composer with inline @-mention autocomplete of workspace members, a note
  list with author and relative time, recent/oldest sort, and edit/delete of
  your own notes (admins any)
- @Mentions fan out to an in-app notification inbox: picking a member inserts
  "@Name" and notifies them on save (never yourself); removing the text before
  saving un-notifies them
- Workspace note templates seeded on first use (Screening call, Client
  submission, Interview feedback) with an "Insert template" composer picker
- Per-record Timeline: a merged, newest-first activity feed built from the
  existing audit log, the application status history, and notes - no earlier
  milestone code changed
- Notification bell in the header with a live unread count, a dropdown list,
  click-to-open the record, and mark-one / mark-all read
- Org-wide Activity feed at `/activity`, each row linking to its record
- New tables (`notes`, `note_mentions`, `notifications`, `note_templates`)
  with row-level security in their creation migration
- Tests: mention-in-body filtering and templates (unit); notes RLS isolation,
  mention-to-notification fan-out and notification read state (DB, CI)

## v0.6.0 - Milestone 5: Applications, Pipeline & Kanban (2026-08-14)

### Added

- Applications: the candidate-to-job junction (unique pair per workspace),
  with a coarse 7-stage pipeline (screening, submitted, interview, offered,
  hired, rejected, archived) and a finer, workspace-configurable status
  dictionary seeded with the 13 Zoho statuses we use, including the
  submitted / approved-by-client / rejected-by-client loop
- Kanban board with native drag-and-drop between stages (optimistic move with
  rollback), a global pipeline page with a job filter, a per-job board, and a
  read-only guard that shows the board but blocks moves
- Append-only application status history (from/to status and stage, actor,
  note) with time-in-stage on the cards and record; per-workspace human ids
  (APP-0001)
- Associate flows from either side (add a candidate to a job, add a job to a
  candidate) with duplicate pairs blocked; a trashed pair is restored rather
  than duplicated
- Application record with a status control (rejections capture a reason),
  owner and rating, and a transition timeline; real pipeline counts on the job
  record and an applications list on the candidate record
- New tables (`applications`, `application_statuses`,
  `application_status_history`) with row-level security in their creation
  migration; the status dictionary seeds lazily on first use
- Perf seed extended with 800 applications across the pipeline

### Changed

- EmergeTech brand foundation: two official brand colours (navy + teal)
  centralized as theme tokens, official logo and favicon, light theme as the
  default (dark still available), and brand-consistent buttons, links,
  navigation and badges

## v0.5.0 - Milestone 4: Jobs (2026-08-14)

### Added

- Jobs: CRUD for a role opened against a client company (company required)
  and routed to an account-manager owner, with an optional hiring contact
  that must belong to the chosen client
- Slim status lifecycle (open, on hold, filled, cancelled, inactive) with a
  quick status control on the record and an audit entry per change
- Employment type (permanent/contract/temporary), work mode
  (onsite/hybrid/remote), location, number of positions, opened and target
  close dates, long-form job description, free-text plus structured salary
  (min/max/currency/period)
- Per-workspace human ids (JOB-0001) via the shared counter
- Job list (search, sort, trash, status + client + owner columns) and a
  record page with inline editing, client and hiring-contact links, and a
  pipeline summary placeholder that Applications (M5) will fill
- New-job modal with a required client picker and a hiring-contact picker
  scoped to the selected client
- New `jobs` table (status/employment-type/work-mode enums) with row-level
  security in its creation migration
- Perf seed extended with 500 jobs
- Tests: job input validation and JOB human id (unit); RLS isolation, job
  counter, company foreign key, hiring-contact scoping and status change (DB)

## v0.4.0 - Milestone 3: Candidates, CV Upload & Dedupe (2026-08-14)

### Added

- Candidates: full profile CRUD (name, title, employer, primary/secondary
  email, phone/mobile, city/country, LinkedIn/website, skills, experience
  years, free-text + structured salary, notice period, source), sourcer owner,
  per-workspace human ids (CAND-0001), soft delete with a 30-day trash
- Candidate education and work-experience sub-records (1:N, add/remove),
  shaped to receive parsed CV data in a later milestone
- CV and document upload to S3-compatible storage (MinIO in dev): server-proxied
  multipart upload with MIME and 15 MB limits, presigned download, delete;
  the primary CV is stored as a `cv`-kind attachment
- Email duplicate detection on create (non-blocking warning) plus a merge tool
  that folds one candidate into another, preserving education, experience and
  attachments and soft-deleting the source
- CSV import wizard: upload, auto-mapped column mapping, dry-run preview with
  per-row errors, import with skip-or-update dedupe by email
- Candidate list (search, sort, trash, source and human-id columns) and a
  record page with inline profile editing, documents, experience and education
- New tables (`candidates`, `candidate_education`, `candidate_experience`,
  `attachments`, `counters`) with row-level security in their creation migration
- Perf seed extended with 10,000 candidates

## v0.3.0 - Milestone 2: Companies & Contacts (2026-08-14)

### Added

- Companies (clients): CRUD with website + normalized domain, industry, size,
  location, phone, description, status (prospect/active/dormant) and an
  account manager owner; field shape mirrors our Zoho Clients for 1:1 import
- Contacts: CRUD with primary/secondary email, work/mobile phone, job title,
  LinkedIn, per-company primary-contact flag (auto-demotes the previous one)
  and support for independent contacts with no company
- Tags schema (`tags` + polymorphic `taggings`, unique per workspace); tag
  management UI deliberately deferred
- Shared list engine: pagination (50 per page, capped at 200), whitelisted
  sorting, escaped case-insensitive search, trash filtering
- Reusable DataTable with server-driven sort/pagination and row navigation;
  list pages with debounced search and role-gated actions
- Record pages with inline field editing, owner selection from workspace
  members, linked-contacts panel and audit-logged mutations
- Duplicate detection on create (company name/domain, contact email):
  warns with links to the existing records, never blocks
- Soft delete with a 30-day trash view and one-click restore
- Row-level security policies on all four new tables in their creation migration
- Perf seed script (`pnpm --filter @emerge/db seed`): 1,000 companies +
  10,000 contacts in a throwaway workspace
- Tests: list-input validation and domain normalization (unit), RLS isolation,
  trash retention window and tag uniqueness for the new tables (DB, CI)
- Product docs: full Zoho Recruit audit, entity model, feature parity matrix,
  migration plan, and the revised M3-M19 roadmap

## v0.2.0 - Milestone 1: Auth, Workspaces, Users & Roles (2026-08-13)

### Added

- Email + password authentication: argon2id hashing, DB-backed sessions with
  hashed tokens (30-day expiry, httpOnly cookies), login, logout, signup with
  workspace creation
- Password reset flow: single-use hashed tokens (1 hour TTL), reset invalidates
  all existing sessions; emails delivered via the worker (BullMQ + SMTP/MailHog)
- Workspaces (tenants) with settings page (name, logo)
- Roles: admin, recruiter, read-only; role changes apply immediately;
  last-admin and self-deactivation guards
- Members management: invite by email (7-day single-use links), pending
  invitation list with revoke, role changes, deactivate/reactivate; invite
  acceptance for both new and existing accounts
- Postgres row-level security as the tenant isolation layer: `emerge_app`
  role + `app.workspace_id` transaction setting, `workspace_isolation`
  policies on all tenant tables; every workspace request runs inside an
  RLS-scoped transaction
- tRPC middleware stack: `protectedProcedure` (session), `workspaceProcedure`
  (RLS transaction + role, blocks writes for read-only), `adminProcedure`
- Audit log: auth and member management events recorded and visible to admins
  under Settings, workspace-scoped via RLS
- Auth UI: login, signup, forgot/reset password, accept-invite, profile
  settings, user menu with role badge
- Tests: permission matrix, RLS isolation, session lifecycle (vitest);
  full signup-invite-accept e2e journey (Playwright, runs in CI)

## v0.1.0 - Milestone 0: Project Foundation (2026-08-13)

### Added

- pnpm monorepo: `apps/web` (Next.js 15, React 19, tRPC 11, Tailwind 4),
  `apps/worker` (BullMQ heartbeat worker), `packages/db` (Drizzle ORM + migrations),
  `packages/core` (shared domain logic), `packages/ui` (shared UI utilities)
- Docker Compose stack: web, worker, PostgreSQL 16, Redis 7, MinIO, with healthchecks;
  one-command boot from `.env.example`
- CI (GitHub Actions): lint, format check, typecheck, unit tests, fresh-database
  migration check, production build, commitlint, Playwright e2e smoke, and a full
  Docker Compose smoke test against `/api/health`
- App shell: sidebar navigation, light/dark theme, dashboard, placeholder routes for
  Phase 1 modules
- `/api/health` endpoint reporting per-dependency status (db, redis, storage)
- tRPC scaffold with `health.ping`, wired to a live API status indicator in the UI
- Governance: branch protection, issue/PR templates, husky commit-msg hook,
  GitHub Milestones M0-M19, project docs (roadmap, 20 milestone specs, 8 ADRs)
