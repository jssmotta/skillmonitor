FEATURE PROMPT 14 - Skill Monitor: Info tab three pie charts (Skills, Support, Total) below the matrix

Run order: 25 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push.
- Do NOT run the application (no dotnet run). Only build and tests.
- Do NOT change anything in the UI beyond what this prompt asks: the Info tab chart layout and ONE "Kind" combo on the Search tab. The numbers matrix, Refresh / Re-scan / About buttons, and the Dark mode checkbox stay the SAME.
- Do NOT install new NuGet packages.
- Do NOT delete or move any file on disk.
- If MSB3026 / MSB3027 (locked file) appears, only report it. Do NOT kill processes.
- Comments and identifiers in American English; on-screen labels stay in English as they are today.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, SQLite). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- After Feature 12 (support .md) and Feature 13 (totals matrix): the Info tab has a Skills / Support / Total matrix (Files, Estimated tokens, Size on disk, Newest, Oldest), the "Skill folders" line, and ONE pie chart beside the matrix titled like "Skills created per month (YYYY-MM) (SKILL.md only)" with a per-month legend. Clicking a slice opens Search filtered by that month (UI 6): Date = Created, From/To = that month, term "SKILL.md", Include archived off; the "Other" slice is not clickable.

Problem: only SKILL.md has a chart. Support .md files and the combined total have none.

Goal: three pie charts side by side, BELOW the matrix: Skills (SKILL.md), Support .md, and Total (Skills + Support), all "created per month (YYYY-MM)".

- Mode: autonomous agent, end to end. Maximum 3 build-and-test cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

1. Locate SkillMonitor.csproj and the test project (absolute paths).
2. Locate the pie control (GDI+), the class/query that builds per-month data, the "Other" grouping rule, the angle math, tooltip/hover if any, and the click that opens Search (UI 6). Print file and method for each.
3. Locate InfoControl: current layout (matrix + pie), how Refresh / Re-scan refresh it, and how the theme is applied.
4. Locate the Search tab filters (Date Created/Modified, From/To, text, Include archived) and how the query is built, so a Kind filter can be added.
5. Confirm the SkillItem.Kind column (Feature 12) and that the current pie filters Kind = 'Skill' (SKILL.md).
If a mandatory item is MISSING, stop and report before changing anything.


SCOPE

A) Info tab layout
1. Top row (auto height): the numbers matrix + "Skill folders" (as today), with Refresh / Re-scan and the Dark mode checkbox in their current positions. The single pie that sat beside the matrix leaves that place.
2. Bottom row (fills the remaining space): three equal-width pie charts side by side, each with its own title and legend:
   - "Skills (SKILL.md) created per month (YYYY-MM)"
   - "Support .md created per month (YYYY-MM)"
   - "Total created per month (YYYY-MM)"
3. Minimum size per chart (for example 360 x 300 DIP). If the window is smaller than needed, the charts panel scrolls (AutoScroll) instead of overlapping or clipping. No overlap on resize or maximize. Respect DPI (PerMonitorV2).
4. The About button stays at the bottom-left of the tab and must not cover any chart.

B) Data and reuse
5. Reuse the SAME pie control (three instances); do not copy the drawing code. The per-month query takes a Kind filter: Skill, Support, or All (Total = Skills SKILL.md + Support).
6. The same "Other" grouping rule and the same date basis (Created) apply to all three.
7. Stable color per month: the same YYYY-MM gets the SAME color on all three charts (map month → color from the Total chart's month set, in chronological order), so the user can compare visually. The "Other" slice always uses the same neutral color (a ThemeManager token such as PieOther).
8. Empty chart (for example Support with no items): show centered "No data" instead of the pie, with no exception.
9. Refresh and Re-scan update all three charts. Toggling Dark mode updates the colors of all three through ThemeManager; no hard-coded colors in the forms.

C) Slice click and Kind filter on Search
10. Add a "Kind" combo on the Search tab with options All, SKILL.md, and Support (default All; All keeps today's search behavior). Match the visual style of the existing combos.
11. Clicking a non-"Other" slice opens Search with Date = Created, From/To = the whole month, Include archived off, empty text, and Kind from the chart: Skills pie → SKILL.md; Support pie → Support; Total pie → All. (This replaces the hard-coded "SKILL.md" term from UI 6 for pie clicks; the Skills pie must still return the SAME item set as before.)
12. The "Other" slice stays non-clickable on all three charts.
13. Time-line clicks (if present) keep filtering Kind = SKILL.md (or equivalent); do not change the Time-line data model.


RESTRICTIONS

- Do not change the numbers matrix or the other tabs (Time-line still counts only Kind = 'Skill' / SKILL.md).
- Do not change the scanner, the watcher, Feature 10 ignored roots, Feature 12 support rules, or the database schema beyond what already exists.
- No hard-coded colors outside ThemeManager.
- Do not create a settings screen.
- Do not refactor beyond what is necessary.


DELIVERABLE

1. Discovery report (FOUND/MISSING with paths).
2. List of created and changed files and a summarized diff.
3. Clean build with the absolute path of the csproj: 0 errors, no new warnings.
4. dotnet test result with counts.
5. Notes for the maintainer. Wait for approval before committing.


MANDATORY TESTS (in `Tests\SkillMonitor.Tests`; each must FAIL if the logic is inverted)

- Data by Kind: fixture with Skill and Support items in different months: Skills month counts only Kind Skill (SKILL.md); Support only Support; Total for each month = Skills + Support. Include one Support-only month and one Skill-only month.
- Empty chart: Support with no items returns empty data without throwing; the UI shows "No data".
- Stable color: the same month gets the SAME color index in all three data sets, even when one set lacks some months (the test fails if the index depends on position inside each chart alone).
- "Other": the grouping rule is identical on all three; the Other slice does not produce a click filter.
- Click → Search filter: slice 2026-08 on the Skills pie sets Kind = SKILL.md; on Support sets Kind = Support; on Total sets Kind = All; From = first day 00:00 and To = last day of the month (local calendar days); text empty.
- Equivalence with UI 6: Search with Kind = SKILL.md for that month returns the same items the old term filter "SKILL.md" would return on the test set.
- Search with Kind = All returns Skill + Support (current behavior preserved).
- Every positive case has an equivalent negative; a test that passes with any input is wrong.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Three pies below the matrix, each with its own title and legend
- [ ] Same month = same color on all three; Other uses a fixed neutral color
- [ ] No data = "No data"; no exceptions
- [ ] Click opens Search with the correct Kind and full month; Other is not clickable
- [ ] Search with Kind = All unchanged for normal typing
- [ ] No overlap on resize/maximize; DPI; light and dark readable
- [ ] Build 0 errors and tests green (or a failure with a known reason, reported)
- [ ] No new NuGet package, no commit/push/deploy, app not run
