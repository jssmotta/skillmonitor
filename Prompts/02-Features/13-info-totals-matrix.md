FEATURE PROMPT 13 - Skill Monitor: Info tab totals matrix (Skills / Support / Total) without file names

Run order: 24 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push.
- Do NOT run the application (no dotnet run). Only build and tests.
- Do NOT change anything in the UI beyond what this prompt asks (only the numbers panel of the Info tab). The pie chart, the buttons of the tab (Refresh and any others that exist, such as Re-scan or About), the Dark mode checkbox, and the other tabs stay the SAME.
- Do NOT install new NuGet packages.
- Do NOT delete or move any file on disk.
- If MSB3026 / MSB3027 (locked file) appears, only report it. Do NOT kill processes.
- Comments and identifiers in American English; on-screen text keeps the current style of the tab (English labels).


CONTEXT

- App: Skill Monitor (Windows Forms .NET, SQLite). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- After Feature 12 (support .md files), the Info tab shows, in a panel of simple rows: Support .md files (count and ~tokens) / Skill folders / Estimated tokens (chars/4) / Size on disk / Newest skill / Oldest skill / Skills (SKILL.md).
  The values of Estimated tokens, Size on disk, Newest, and Oldest count ONLY SKILL.md (Kind = 'Skill'), but the label does not say so, and there is no overall total. The status bar already shows Items = Skill + Support.
- Also, the Newest/Oldest rows show the skill NAME next to the date, which takes a lot of horizontal space (long names collide with the neighboring columns once there are three columns).

Goal: replace that panel with a small matrix of three columns: SKILL.md only, the other .md files ("Support") only, and the TOTAL. The Newest and Oldest rows show only the date and time; the name goes to a tooltip.

- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

1. Locate SkillMonitor.csproj and the test project (absolute paths).
2. Locate InfoControl, InfoStats, and the info stats provider: how each value is computed today (counts, sum of TokenEst/CharCount, sum of sizes, newest/oldest, and the handling of tokens that are still "not computed").
3. Locate the row helper (AddRow or equivalent) and how the theme is applied to the panel.
4. Confirm where the Newest/Oldest date comes from (Created) and keep EXACTLY the same basis for the three columns.
If a mandatory item is MISSING, stop and report before changing anything.


SCOPE

1. Replace the panel with a matrix (a TableLayoutPanel or the pattern already used in the project) with a header and these columns:
   - row label | "Skills (SKILL.md)" | "Support .md" | "Total"
2. Rows:
   - "Files": count (Skills = Kind 'Skill'; Support = Kind 'Support'; Total = sum).
   - "Estimated tokens (chars/4)": sum of the estimated tokens of each column; Total = sum of the two. If there are items whose token value is not computed yet, show the value with a "~" prefix and, in parentheses, how many are missing (for example "~1,970 (12 pending)"); with no pending items, no prefix.
   - "Size on disk": sum of the sizes; Total = sum; same unit format used today (KB/MB/GB).
   - "Newest": date and time of the newest item of each column; Total = the newest of the two.
   - "Oldest": the same, the oldest; Total = the oldest of the two.
3. NO FILE NAME in the matrix: the Newest and Oldest cells show only the date and time in the format dd/MM/yyyy HH:mm:ss. The skill/file name and the FULL original path go into the cell's tooltip (name on the first line, path on the second). The calculator still returns name and path with each date, so the tooltip and the "Total" column (which picks one of the two) stay correct.
4. The "Skill folders" row stays ONCE, below the matrix, for Skills only (it makes no sense for Support).
5. If Support is empty: show 0 in Files/Tokens/Size and "-" in Newest/Oldest (no tooltip); the Total equals Skills. Never an exception or a division by zero.
6. Remove the old "Support .md files" row (the matrix replaces it). The pie and the Time-line keep counting ONLY Kind = 'Skill', with no change. For clarity you may add the text "(SKILL.md only)" to the pie title, keeping the rest of the title.
7. Alignment: numbers right-aligned; thousands separator per the current culture (as today); the Total column in bold. Colors ONLY through the ThemeManager (light and dark), no hard-coding. Respect DPI. No overlap when the window is resized, including with long dates and large numbers.
8. The computation lives in a pure, testable function (for example InfoTotalsCalculator) that receives the Skill and Support aggregates and returns the matrix; the info stats provider only supplies the aggregates by Kind. The text shown in a cell comes from a pure formatting function (testable).


RESTRICTIONS

- No change to the database, the scanner, the watcher, or the other tabs.
- Do not change the rule of Feature 12 (what Support is) nor the ignored roots of Feature 10.
- Do not create new columns elsewhere, nor a settings screen.
- Do not refactor beyond what is necessary.


DELIVERABLE

1. Discovery report (FOUND/MISSING with paths).
2. List of created and changed files and a summarized diff.
3. Clean build with the absolute path of the csproj: 0 errors, no new warnings.
4. dotnet test result with counts.
5. Notes for the maintainer. Wait for approval before committing.


MANDATORY TESTS (in `Tests\SkillMonitor.Tests`; each must FAIL if the logic is inverted)

- Calculator: Files total = skills + support; tokens total = sum; size total = sum; Newest total = the maximum of the two columns; Oldest total = the minimum (include a case where the maximum is in Support and another where it is in Skills).
- Empty Support: zeros, "-" in Newest/Oldest, Total = Skills, no exception.
- Pending tokens: with N items not computed, the value shows "~" and "(N pending)"; with 0 pending, no prefix.
- Empty Skills and full Support also produces no exception.
- Cell text: the Newest/Oldest cell text contains the date and does NOT contain the name; the tooltip text contains both the name and the full path; the "Total" cell tooltip belongs to the item that won the comparison.
- Example fixture: Skill = 813 files / 2,146,074 tokens; Support = 1,970 files / 2,070,794 tokens; expected Total = 2,783 files / 4,216,868 tokens.
- Every positive case has an equivalent negative; a test that passes with any input is wrong.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Skills / Support / Total matrix in the Info tab; nothing else changed in the UI
- [ ] Newest/Oldest show only date and time; name and path in the tooltip
- [ ] Total = correct sum (2,783 files and 4,216,868 tokens in the fixture)
- [ ] Pie and Time-line still count only SKILL.md
- [ ] Colors through the ThemeManager, light and dark legible, no overlap when resizing
- [ ] Build 0 errors and tests green (or a failure with a known reason, reported)
- [ ] No new NuGet package, no commit/push/deploy, app not run
