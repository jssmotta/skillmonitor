UI PROMPT 7 - Skill Monitor: "Time-line" tab (chart over time, newest on the right, dynamic loading when scrolling left)

Run order: 16 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the existing UI beyond what this prompt describes.
- Do NOT install new NuGet packages (no chart library, not even the Chart control). The chart is a GDI+ control of our own.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor` (app in `SkillMonitor\SkillMonitor.csproj`), tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Already exist: the tabs Check new items, Downloads, Items by Folder, Search, Tree Skills, and Info; ColorTabControl (SkillMonitor.Controls) with per-tab color; ThemeManager light/dark; the Info tab with the "Skills created per month" pie (month by the Created date in local time, only active SKILL.md items with Source = 'Skills'); clicking a slice opens Search filtered by the month (a SearchBarControl method that receives the first and last day).
- Goal: a new "Time-line" tab with a bar chart over time: how many skills were created per period. The initial view shows the NEWEST period against the right edge; when scrolling the horizontal bar to the left, older periods are loaded on demand.
- Tab position: after "Tree Skills" and before "Info". Final order: Check new items, Downloads, Items by Folder, Search, Tree Skills, Time-line, Info. Exact title: "Time-line". Own color in ColorTabControl (pastel orange/peach, #FAD0A5, distinct from the others).
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Time-line ===
SkillTabsControl and ColorTabControl (how to add a tab and a color) : FOUND (path)
InfoControl, PieChartControl, InfoStatsProvider (definition of skill/active/Source and local-month grouping) : FOUND (paths)
How Created is stored in the item (UTC/local, format) and existing indexes : FOUND (path)
SearchBarControl method that applies the month filter (UI 6) and how Info -> Search navigation is done : FOUND (paths)
Inventory change event : FOUND (path)
ThemeManager (tokens, ThemeChanged event) : FOUND (path)
Test project : FOUND (path)
===================================
If the month filter method from UI 6 or ColorTabControl is MISSING, stop and report.


SCOPE

PART A - DATA (pure service, no UI)

A1. TimelineQueryService with aggregate, cancellable (CancellationToken) SQL queries, all over active SKILL.md items with Source = 'Skills' (same definition as the Info tab and the pie; Downloads, archived items, and files that are not SKILL.md are left out):
   - GetRange(): oldest and newest Created date (local time), ignoring the "Unknown" bucket (see A3).
   - GetBuckets(from, to, granularity): count per period inside the window.
   - GetGlobalMax(granularity): the highest count of any period in that granularity (so the vertical scale stays stable while scrolling). Cache invalidated by the inventory change event.
   - GetSkillNames(bucket, take = 5): names of the skills of the period (oldest first) for the tooltip.
A2. Granularities: Month (default), Week (ISO week, starts on Monday), and Day. Grouping ALWAYS by the Created date in local time, with the same day-edge rule as the Search date filter and the Info tab (correct UTC/local conversion; an item at 23:59:59 belongs to its day; 00:00:00 to the next day). Reuse the existing conversion logic; do not create a second one.
A3. Invalid dates: items with Created before 2000-01-01 (e.g. 1980-01-01, the default date of files extracted from a zip) are grouped into ONE special bucket "Unknown (before 2000)", positioned at the far left of the chart, separated from the axis by a visual break. This avoids an axis with decades of emptiness.
A4. Consistency: the sum of the bars of a month (any granularity) must equal the count of the same month's slice in the pie (InfoStatsProvider).

PART B - TimelineChartControl (GDI+)

B1. Axis and scrolling
   - Own horizontal scroll bar (System.Windows.Forms.HScrollBar; do not use Windows Forms AutoScroll because of its width limit). The total extent is virtual: from the oldest bucket (after "Unknown") to the newest, in the current granularity.
   - Width of each period (DPI scaled): Month 48 px, Week 24 px, Day 14 px.
   - When opening the tab (and when changing granularity), the scroll sits at the RIGHT end: the newest period against the right edge. A "Latest" button returns to that point.
   - "Follow newest": if the user is at the right end when a new skill arrives, the view stays stuck to the right; if at another position, the position is preserved.
   - The mouse wheel scrolls horizontally (including the touchpad horizontal wheel). Keyboard: arrows, PageUp/PageDown, Home (oldest), End (newest).
B2. Dynamic loading
   - Only the visible periods (plus a margin of two screen widths on each side) are queried. When scrolling left, the neighboring window is loaded in the background (query A1), with a cache by (granularity, window).
   - While the window has not arrived, the space shows a discreet loading indicator (hatched/faded area), never a false zero. Obsolete queries (the user already scrolled elsewhere) are cancelled; an out-of-order response never overwrites a newer result.
   - No query or I/O on the UI thread. Screen updates only on the UI thread.
B3. Drawing
   - Bars of the skill count per period; vertical scale fixed by GetGlobalMax, with ticks at round numbers (1, 2, 5, 10...) and a Y axis fixed on the left that does not scroll along.
   - X-axis labels without clutter: Month = "YYYY-MM" (or "MM" with the year as a separator, if the width demands), Week = date of the Monday, Day = day of the month; a vertical line and label at each year turn (and at each month turn, in the Week and Day granularities).
   - Period with no skills: a thin baseline (not a bar).
   - The count value appears above the bar when the width allows.
   - Hover: highlighted bar and tooltip "<period>: N skills" + up to 5 names ("+M more" if there are more). Hand cursor over bars with N > 0.
   - Double buffering, anti-aliasing, DPI scaling (DeviceDpi), and resizing without distortion.
   - No data: centered text "No data".
B4. Click
   - Clicking a bar with N > 0 opens the Search tab filtered by the period, reusing the UI 6 method (Date = Created, period From/To, text "SKILL.md", Include archived unchecked, immediate search). Month = first to last day; Week = Monday to Sunday; Day = the day itself. Adjust the UI 6 method to accept null From and/or To (unchecked field) without changing its current behavior.
   - Click on the "Unknown (before 2000)" bucket: Search with From unchecked and To = 1999-12-31.
B5. Accessibility and theme
   - AccessibleName "Skills timeline"; keyboard focus as in B1.
   - Colors only through ThemeManager tokens (bars, axes, text, hatch, highlight), light and dark, minimum contrast 4.5:1 for text. Reacts to ThemeChanged with the app open. No new fixed colors.

PART C - "TIME-LINE" TAB

C1. TimelineControl hosted as a tab (one UserControl per responsibility): top bar with the "Zoom" ComboBox (Month, Week, Day; default Month; read-only), the "Latest" button, and a summary label ("N skills, <oldest period> to <newest period>"); below, the TimelineChartControl filling the rest.
C2. Changing the zoom preserves the center date of the view (if it exists in the new granularity) or the right end (if the view was stuck to the right).
C3. Refresh: when the tab is activated and when the inventory changes (1 s debounce), invalidate the cache and reload the visible window in the background, preserving the scroll position (except "Follow newest").
C4. Do not persist zoom or position.


RESTRICTIONS

- Do not change the scanner, watcher, grids, editor, diff, Risk, Downloads, Info (beyond nothing), Tree Skills, the context menu, or the existing pie calculation.
- The only change to existing code is: register the tab in SkillTabsControl and make From/To nullable in the UI 6 method.
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`; no real UI):
  1. Bucketing (pure): month, ISO week (Monday, year turn, week 53), day; item at 23:59:59 and 00:00:00 at the edge; local time zone; the "Unknown" bucket for dates before 2000-01-01 and an item of 2000-01-01 outside it.
  2. Axis math: period index <-> pixel offset <-> date; total extent; initial position at the right end; Home/End; preserving the center date when changing zoom; "Follow newest".
  3. On-demand loading: only the visible window + margin is queried; an obsolete query is cancelled; an out-of-order response does not overwrite; cache by (granularity, window) and invalidation by inventory change (use a fake data service).
  4. Consistency in a temporary SQLite database: sum of the bars of the month = the month's slice in InfoStatsProvider; Downloads, archived, and non-SKILL.md files stay out; GetGlobalMax correct per granularity.
  5. Hit-test bar -> period -> (from, to) for Month/Week/Day and "Unknown"; a click on a period with no skills does nothing.
  6. Vertical scale: round ticks for maximums such as 1, 7, 23, 112.
  Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path) and full dotnet test output: 0 errors, 0 new warnings, tests green.
4. A few lines describing how Created is grouped in SQL (and whether grouping in memory was needed to respect local time) and confirmation of consistency with the pie.
5. Notes for the maintainer. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] "Time-line" tab between Tree Skills and Info, with its own color
- [ ] Newest stuck to the right on open; Latest button; follow newest
- [ ] On-demand loading by window, with cache, cancellation, and loading indicator (never a false zero)
- [ ] Own horizontal scroll (HScrollBar), mouse wheel, keyboard
- [ ] Zoom Month/Week/Day preserving the position
- [ ] "Unknown (before 2000)" bucket at the far left
- [ ] Stable Y scale (global max) and labels without clutter
- [ ] Tooltip with names; click opens Search filtered (nullable From/To adjusted without changing the old behavior)
- [ ] Sum of bars = pie count; Downloads/archived/non-SKILL.md out
- [ ] Light and dark themes by tokens; DPI; no new fixed colors
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
