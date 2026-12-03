UI PROMPT 4 - Skill Monitor: "Est. Tokens" column in all grids

Run order: 9 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the UI beyond what this prompt describes.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.
- Do NOT create a second token-counting mechanism: reuse what Feature 2 created.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Feature 2 already created in the item table the columns CharCount and TokenEst (estimate = ceil(CharCount / 4)), the fill by the scanner/save flow, the background backfill that reads files one by one and stores without generating New/Changed events, and a lightweight "tokens written" event. This prompt only SHOWS that data in the grids. If TokenEst does not exist, stop and report.
- All grids (Check new items, Items by Folder, Search, Tree Skills) use SkillGridControl: the change is made once there.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Tokens column ===
SkillGridControl : FOUND (path) - current columns, order, widths, how sorting is done (comparer by type, e.g. Created/Modified/Size by value)
Grid row data model and the query that feeds each tab (4 tabs) : FOUND (paths)
Item table TokenEst / CharCount and the Feature 2 backfill : FOUND (path)
Event raised when the backfill stores a batch : FOUND (path) | DOES NOT EXIST (must be created)
Inventory change event : FOUND (path)
Persistence of column layout : FOUND | DOES NOT EXIST
Test project : FOUND (path)
===================================
If SkillGridControl or TokenEst is MISSING, stop and report.


SCOPE

1. New "Est. Tokens" column in SkillGridControl, present in every tab that uses SkillGridControl.
   - Position: right after "Created". Visible by default. Widths and other columns unchanged (the grid area keeps horizontal scrolling).
   - Header tooltip: "Estimated tokens (characters / 4)".
   - Value: the item's TokenEst, right-aligned, with the thousands separator of the current culture (e.g. 8,192).
   - Item with no computed value yet (TokenEst NULL, waiting for the backfill): show "..." (never 0, to avoid confusion with an empty or binary file).
   - Binary item or above 2 MB (TokenEst = 0 by Feature 2): show "-".
   - Archived items also show the value.

2. Sorting: clicking the header sorts by the NUMERIC VALUE (never by the formatted text: 9 < 10 < 100). Items with no computed value ("...") count as the lowest possible value. Same pattern as the other sortable headers (toggle asc/desc, sort arrow, tie-break by the rule the grid already uses). The default sorting of each tab does not change.

3. Data feed: include TokenEst in the queries of every tab that uses SkillGridControl and in the grid row model (read-only; the grid never computes tokens or reads files).

4. Refresh while the backfill runs (first use, "one by one"):
   - When the backfill (or the scanner/save) stores a batch, the grid updates ONLY the affected cells/rows, without reloading the whole list, without flicker, and without losing selection, scroll position, or the current sorting.
   - If the grid is sorted by Est. Tokens, reorder in a controlled way at the end of each batch (at most once per second), keeping the selected item visible and selected.
   - Debounce of 500 ms to 1 s to group batches. If there is no "tokens written" event, create a lightweight one at the point where the backfill stores the batch.
   - When saving a file in the editor, the row value updates (Feature 2 already recomputes and stores; the grid only needs to reflect it).
   - Rename/archive/restore do not change TokenEst; the cell keeps the same value.

5. Theme: cells, header, and tooltip respect the ThemeManager (light and dark), with no new fixed colors.

6. Info tab: do not change it. Its total of tokens keeps coming from the same data; only confirm in the Deliverable that the numbers are consistent (sum of the column over active items = Info total).


RESTRICTIONS

- Do not change the scanner, watcher, backfill, editor, diff, Risk, archiving, and rename beyond what is needed to publish the batch-stored event (item 4).
- Do not read files from the grid.
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`): the numeric comparer of the column (9 < 10 < 100; no value = lowest; asc and desc), the cell formatting (NULL = "...", 0 = "-", number with thousands separator), and the partial row update (only the affected rows change; selection and sorting preserved). Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path): 0 errors and 0 new warnings. Full dotnet test output.
4. Confirmation that the column appears in every tab that uses SkillGridControl (say where).
5. Notes for the maintainer. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change; Feature 2 TokenEst reused (no new mechanism)
- [ ] "Est. Tokens" column right after Created, in the 4 tabs, right-aligned
- [ ] NULL = "...", 0 = "-", number with thousands separator
- [ ] Numeric sorting, no value = lowest; default sorting of the tabs unchanged
- [ ] Partial refresh during the backfill, without losing selection, scroll, and sorting
- [ ] The grid never reads files or computes tokens
- [ ] Light and dark themes covered
- [ ] Sum of the column (active items) consistent with the Info total
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
