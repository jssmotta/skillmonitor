FEATURE PROMPT 5 - Skill Monitor: start and end date filter in the Search tab

Run order: 11 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the UI beyond what this prompt describes. With no date checked, the Search tab behaves exactly as it does today.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- The "Search" tab has the SearchBarControl with an incremental text filter (300 ms debounce) and the "Include archived" checkbox. This prompt adds a date range filter to THAT tab. The other tabs do not change.
- Already executed: Initial 1-2, Features 1-4, UI 1-4 (dark theme, Est. Tokens column, context menu, etc.).
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Search date filter ===
SearchBarControl : FOUND (path) - current controls, debounce, event that triggers the search
Where the text filter is applied (SQL or memory) and how Created/Modified are stored (UTC or local, format) : FOUND (paths)
How the grid displays Created/Modified (conversion to local) : FOUND (path)
ThemeManager and how input controls are themed : FOUND (path)
Test project : FOUND (path)
===================================
If SearchBarControl is MISSING, stop and report.


SCOPE

1. In SearchBarControl, next to the text filter and "Include archived", add:
   - ComboBox "Date" with the options "Created" and "Modified" (default: Created). Read-only (DropDownList).
   - DateTimePicker "From" with checkbox (ShowCheckBox = true), format dd/MM/yyyy. Unchecked = no start limit. Starts unchecked.
   - DateTimePicker "To" with checkbox (ShowCheckBox = true), format dd/MM/yyyy. Unchecked = no end limit. Starts unchecked.
   - "Clear dates" button: unchecks From and To (does not touch the text, the "Date" ComboBox, or "Include archived").
   - If the bar width gets small, the bar wraps into two lines or scrolls without hiding controls; nothing may be cut off.

2. Filter rules
   - Compares by the date chosen in the "Date" ComboBox (Created or Modified), in LOCAL TIME, the same one the grid displays.
   - From is inclusive starting at 00:00:00 of the chosen day. To is inclusive through the end of the chosen day (an item at 23:59:59 of the "To" day is included). Implement as: value >= start of the From day AND value < start of the day after the To day.
   - Combines with the text filter and with "Include archived" by AND. The text keeps the same rule as today (skill name, file, folder name/path; contains; case- and accent-insensitive).
   - Only From checked = from that day on; only To checked = up to that day; both = range.
   - From later than To: do not swap the values by yourself; show an empty grid and a short notice next to the pickers ("From is after To") while the condition lasts.
   - Changing any date control triggers the search with the same 300 ms debounce as the text. Changing the "Date" ComboBox also does.
   - If today the Search tab only shows results when text is typed, keep that behavior when no date is checked; with at least one date checked, the search runs even with empty text (the date filter alone is already a valid filter). Record in the Deliverable what Discovery found about this.
   - Correct UTC/local conversion: if the dates are stored in UTC, convert the local day limits to UTC before comparing (or convert the value to local, following the pattern the app already uses). Do not let the filter be off by 3 hours at the day edge.

3. The filter is applied in the same layer where the text filter is already applied (SQL or memory), without creating a second search path. If SQL, use parameters (never concatenate dates into the command text).

4. Persistence: the date values are NOT saved (the tab starts without a date filter every time the app opens). The state of the "Date" ComboBox is not saved either.

5. Theme: ComboBox, DateTimePickers, and button respect the ThemeManager (light and dark) as far as WinForms allows. The drop-down calendar of the DateTimePicker does not accept a dark theme reliably: do not try hacks; record this limitation in the Deliverable.


RESTRICTIONS

- Do not change the other tabs, the grid, the scanner, the watcher, the editor, the diff, Risk, the context menu, or the Info tab.
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`; the range logic must be pure, with no UI): only From; only To; both; an item exactly at 00:00:00 of From (included); an item at 23:59:59.999 of the To day (included); an item at 00:00:00 of the day after To (not included); From > To (empty); no dates (everything passes); Created vs Modified; UTC/local conversion at the day edge; combination with text. Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path): 0 errors and 0 new warnings. Full dotnet test output.
4. What Discovery found about UTC/local storage and about searching with empty text, and the decision taken.
5. Notes for the maintainer (calendar limitation in the dark theme). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Controls: Date ComboBox (Created/Modified), From and To with checkbox, Clear dates button
- [ ] With no date checked, the Search tab behaves as before
- [ ] From inclusive, To inclusive through the end of the day; AND with text and Include archived
- [ ] From later than To shows a notice and an empty grid, without swapping values
- [ ] 300 ms debounce for text and dates; parameterized query if SQL
- [ ] Correct local time at the day edge (UTC/local)
- [ ] Nothing persisted; other tabs unchanged
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
