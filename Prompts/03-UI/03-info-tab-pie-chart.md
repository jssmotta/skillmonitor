UI PROMPT 3 - Skill Monitor: "Info" tab (totals + pie chart) and the "Dark mode" checkbox

Run order: 7 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of any existing UI beyond what this prompt describes.
- Do NOT install new NuGet packages (no chart library). The pie chart is drawn with GDI+ in a control of our own.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Source in `src\SkillMonitor`, tests in `Tests\SkillMonitor.Tests`.
- Already executed: Initial 1-2, Feature 1 (Risk), UI 1 (Tree Skills), Feature 2 (CharCount/TokenEst columns and backfill), UI 2 (ThemeManager). If the Tree Skills tab, the Risk view, the token columns, or the ThemeManager do not exist, stop and report in the Discovery.
- Final tab order after this prompt: Check new items, Items by Folder, Search, Tree Skills, Info.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Info tab ===
csproj : FOUND (path) | MISSING
SkillTabsControl : FOUND (path)
Item table schema (columns, including CharCount/TokenEst) : FOUND (path)
Settings table/methods : FOUND (path)
Event that signals inventory changes : FOUND (path)
ThemeManager (tokens, ThemeChanged, pie palette, SetTheme) : FOUND (path)
Test project : FOUND (path)
===================================
If the csproj or items from earlier prompts are MISSING, stop and report.


SCOPE

PART A - "INFO" TAB

Definitions (valid for the whole Info tab): consider only ACTIVE (non-archived) items. "Skill" = a file named SKILL.md (case-insensitive). Dates in local time, based on the creation date (Created) that the grid already uses.

A1. InfoStatsProvider (pure service, no UI, testable)

Returns an InfoStats record with:
- SkillsCount: total of active SKILL.md files.
- SkillFolderCount: total of distinct folders that contain at least one active SKILL.md.
- TotalTokens: sum of TokenEst of all active text items (estimate chars/4, from the inventory column; do not compute tokens here).
- TotalBytes: sum of the sizes (Length) of all active items.
- Newest and Oldest: creation date, skill name, and original path, among the active SKILL.md files (newest and oldest).
- SkillsByMonth: list of (key "YYYY-MM", count) of active SKILL.md files, grouped by creation date in local time, in chronological order.
Empty inventory = zeros and null dates (the UI shows "-"). Queries through aggregate SQL; do not load everything into memory to add up.

A2. "Info" tab (InfoControl), the last tab

1. Totals block, label on the left and value on the right, in this order:
   Skills (SKILL.md) | Skill folders | Estimated tokens (chars/4) | Size on disk (sum of sizes; format B/KB/MB/GB) | Newest skill (date time + name) | Oldest skill (date time + name)
   The full path of Newest and Oldest appears in a tooltip. Date format: dd/MM/yyyy HH:mm:ss.
2. Next to it (or below, if the width is small), the pie chart "Skills created per month (YYYY-MM)".
3. Refresh: when the tab is activated and when the inventory changes (1 s debounce). The calculation runs in the background and the result is applied on the UI thread. An out-of-order response must not overwrite a newer result.
4. "Refresh" button in the tab.
5. At the top of the tab, aligned to the right: a "Dark mode" checkbox. Checking/unchecking calls ThemeManager.SetTheme (applies instantly across the whole app, including tabs not yet opened, and persists in Settings). The checkbox reflects the current theme and reacts to ThemeChanged.

A3. PieChartControl (own control, GDI+)

1. Double buffered, anti-aliasing, resizes without distortion (perfect circle, safe minimum size).
2. Slices in chronological order, clockwise starting at 12 o'clock. A single slice = full circle. No data = centered text "No data".
3. Legend beside/below with one line per slice: color swatch, "YYYY-MM", count, and percentage (the information never depends on color alone).
4. More than 12 months: keep the 11 months with the highest count and group the rest into one slice "Other (N months)".
5. Hover on a slice or on a legend line: light highlight + tooltip "YYYY-MM: N skills (P%)".
6. Colors come from the ThemeManager pie palette, with a slice border in the control's background color. Colors must be distinguishable from one another in the light and dark themes.
7. Keep the slice-grouping logic (including the "Other" slice) in a pure, testable method that exposes each slice's month key (the key is not available for "Other").


RESTRICTIONS

- One control per responsibility; MainForm stays thin.
- No hard-coded paths; no new packages. Colors only through ThemeManager tokens.
- Do not change the scanner, watcher, archiving, editor, and diff.
- Do not refactor beyond what is necessary.
- Tests (in `Tests\SkillMonitor.Tests`; temporary or in-memory SQLite database): InfoStatsProvider (count of skills and folders, sum of tokens and bytes, newest and oldest, YYYY-MM grouping in local time, archived items excluded, empty inventory); the "Other" slice grouping of the pie (more than 12 months: 11 kept by highest count + "Other (N months)", chronological order preserved); the rule that the Info total of tokens equals the sum of TokenEst of active items. Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path): 0 errors and 0 new warnings. Output of dotnet test.
4. Notes for the maintainer (decisions made, points of attention). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change; items from earlier prompts confirmed
- [ ] Totals computed by aggregate SQL, active items only
- [ ] Pie in GDI+ without a library; legend with values; "Other" grouping above 12 months
- [ ] Info is the last tab; background refresh without out-of-order overwrite
- [ ] "Dark mode" checkbox at the top of the tab, wired to ThemeManager
- [ ] Colors only from ThemeManager tokens
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
