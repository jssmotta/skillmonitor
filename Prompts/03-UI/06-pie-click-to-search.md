UI PROMPT 6 - Skill Monitor: clicking a pie slice (Info tab) opens the Search tab filtered by month (YYYY-MM)

Run order: 15 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the UI beyond what this prompt describes. Using the Search tab normally stays exactly as it is today.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor` (app in `SkillMonitor\SkillMonitor.csproj`), tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Already exist: the Info tab with PieChartControl (GDI+, "Skills created per month (YYYY-MM)", month by the Created date in local time, only active SKILL.md items with Source = 'Skills', "Other (N months)" slice when there are more than 12 months) and the Search tab with the text filter, "Include archived", the "Date" ComboBox (Created/Modified), From/To with checkbox, and "Clear dates" (UI 3, Feature 5, UI 5, Feature 7).
- Goal: clicking a pie slice (or its line in the legend) takes the user to the Search tab already filtered by that month, so that the list shows exactly the skills counted in the slice.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Pie click to Search ===
PieChartControl (hit-test, hover, legend, slice data with the YYYY-MM key and the Other slice) : FOUND (path)
InfoControl and how it communicates with SkillTabsControl : FOUND (paths)
SkillTabsControl and how the active tab is switched (ColorTabControl.SelectedTab or equivalent) : FOUND (path)
SearchBarControl / SearchService / date range (how text, Date, From, To, and Include archived are applied and triggered) : FOUND (paths)
Exact definition of "skill" and of active items in InfoStatsProvider (SKILL.md, Source = 'Skills', not archived) : FOUND (path)
Test project : FOUND (path)
===================================
If PieChartControl or SearchBarControl is MISSING, stop and report.


SCOPE

1. PieChartControl
   - New event SliceActivated carrying the month key ("YYYY-MM"), raised by a left click on a slice or on the corresponding legend line.
   - Hand cursor when hovering over a clickable slice or line; the current hover and tooltip continue.
   - The "Other (N months)" slice is NOT clickable (does not open Search, normal cursor, the tooltip keeps explaining that it groups N months).
   - Hit-test by geometry (angle and radius) isolated in a pure, testable method; a click outside the circle, outside the legend, or with no data does nothing. A single slice (full circle) is also clickable.

2. Month to filter conversion
   - Pure method: key "YYYY-MM" -> (first day of the month, last day of the month) using the real calendar (leap-year February, 30/31-day months, December). An invalid key is ignored without error.

3. Apply the filter in the Search tab
   - New method in SearchBarControl (for example ApplyMonthFilter(from, to)) that sets: "Date" ComboBox = Created; "From" checked with the first day; "To" checked with the last day; "Include archived" unchecked; text field = "SKILL.md" (this restricts the search to SKILL.md files and makes the count match the slice; the text stays visible and the user can erase it). The search runs IMMEDIATELY (without waiting for the 300 ms debounce).
   - The previous state of the Search tab (text, dates, ComboBox, Include archived) is replaced; nothing is saved.
   - After applying, the first row of the result is NOT selected automatically (do not mark an item as seen without the user choosing).

4. Navigation
   - InfoControl forwards the event to SkillTabsControl, which activates the Search tab (same mechanism already used to switch tabs) and calls the method from item 3. Tab order and the rest of the tab behavior do not change. The tab-switch event keeps firing normally.

5. Count consistency
   - The Search result for a month must contain exactly the same items the slice counts: SKILL.md, active, Source = 'Skills' (Downloads excluded), month by the Created date in local time, same day-edge rule as the date filter. If you find a divergence (for example, the text search matching a file that is not SKILL.md), fix the shortcut's text filter minimally and report it in the Deliverable.

6. Theme: no new visuals besides the cursor. No new fixed colors.


RESTRICTIONS

- Do not change the scanner, watcher, grid, editor, diff, Risk, context menu, the Downloads tab, or the pie calculation (only expose the month key per slice, if not yet accessible).
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`; no real UI): pie hit-test (each slice, outside the circle, single slice, "Other" slice not activatable, legend); YYYY-MM to first/last day conversion (2028-02 = 29 days, 2027-02 = 28, 2026-12 ends on 31, invalid key); filter application (resulting state: Created, From, To, text "SKILL.md", Include archived unchecked); and count consistency between the slice (InfoStatsProvider) and the search result (SearchService) in a temporary SQLite database with: items from several months, non-SKILL.md items in the same month, an archived item, a Downloads item, and items on the day edge (23:59:59 of the last day and 00:00:00 of the first day of the next month). Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path) and full dotnet test output: 0 errors, 0 new warnings, tests green.
4. Count divergences found and how they were resolved (if any).
5. Notes for the maintainer. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Click on the slice and on the legend line triggers navigation; hand cursor
- [ ] "Other" slice not clickable
- [ ] Search opens with Date = Created, month From/To, text "SKILL.md", Include archived unchecked, immediate search
- [ ] Result count = slice count (includes edge, archived, and Downloads tests)
- [ ] Using the Search tab normally stays the same
- [ ] No item selected or marked as seen automatically
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
