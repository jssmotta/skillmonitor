FEATURE PROMPT 11 - Skill Monitor: link/status contrast in the dark theme and long paths with middle ellipsis

Run order: 22 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push.
- Do NOT run the application (no dotnet run). Only build and tests.
- Do NOT change anything in the UI beyond what this prompt asks. Layout, positions, sizes, click behavior, and the default light theme stay the SAME.
- Do NOT install new NuGet packages.
- If MSB3026 / MSB3027 (locked file) appears, only report it. Do NOT kill processes.
- Comments and identifiers in American English; user-facing text in American English.


CONTEXT

- App: Skill Monitor (Windows Forms .NET). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. ThemeManager with Light/Dark tokens (UI prompt 2). Confirm in Discovery.
- Already executed: at least Initial 1 and UI 2 (theme) and UI 3 (Info tab), plus the status bar from Initial 1.

Two visual defects confirmed on a screenshot, DARK theme:
1. The "No item selected" message in the status bar (lower-left corner) and the "Original path" link use the default system blue (LinkColor / blue ForeColor), with very low contrast on the dark background.
2. Long paths (the "Original path" link and the path text in the status bar or in the detail panel) overflow the available space and are cut off at the end, hiding the file name, which is the most important part.

- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

1. Locate SkillMonitor.csproj and the test project (absolute paths).
2. Locate the ThemeManager and the list of color tokens (Light and Dark). Print the name of every existing token related to text, links, and the status bar.
3. Locate ALL controls that show a file path and/or use a link color: the "Original path" LinkLabel, the status bar ("No item selected", "Items: N", "Pending: N", and the path/SHA-256 text if present), and any path label in the tabs. Print file, control name, and current color (LinkColor, ActiveLinkColor, VisitedLinkColor, ForeColor).
4. Locate where the theme is applied to those controls (ThemeManager.Apply or equivalent) and confirm they are re-applied when the user toggles Dark mode.
If a mandatory item is MISSING, stop and report before changing anything.


SCOPE

A) Colors per theme (color only)
1. Add to the ThemeManager tokens for: LinkText, LinkTextActive, LinkTextDisabled, and StatusBarText (or reuse an existing token if an equivalent already exists; do not duplicate).
2. Dark theme: use a legible light blue (initial suggestion: #6CB6FF for the link, #9CCBFF for the active link, light gray for StatusBarText and for disabled text). You may adjust, AS LONG AS the WCAG contrast ratio against the control's real background is >= 4.5:1 (>= 3:1 only for the disabled state).
3. Light theme: keep the current look (default link blue) IF it already meets 4.5:1 on the light background; otherwise adjust only what is necessary.
4. Apply to the controls found in Discovery: LinkColor, ActiveLinkColor, VisitedLinkColor (all), DisabledLinkColor, and the ForeColor of the status bar message. The "No item selected" message must use StatusBarText, NOT blue.
5. Everything must update when Dark mode is toggled, without restarting the app.

B) Long path with ellipsis in the MIDDLE
1. Create a pure, testable helper (for example PathDisplay.MiddleEllipsis(string path, Func<string,int> measureWidth, int maxWidth)): if the path fits, return it unchanged; if not, keep the beginning (the drive and the first folders) and the END (the file name and the parent folder) and insert "..." in the middle. The file name must NEVER be cut while it fits by itself; if even the name does not fit, truncate the name with "..." at its end.
2. Use TextRenderer.MeasureText (or the pattern already used in the project) to measure, and recompute on window resize and on a theme/font change.
3. Apply it to the "Original path" link and to any path text identified in Discovery. The ToolTip of these controls shows the FULL path. Clicking keeps doing exactly what it does today with the FULL path (never the shortened text).
4. If there is SHA-256 text in the status bar that overlaps "Items", make sure the shortened path respects the free width (do not reintroduce the overlap).


RESTRICTIONS

- No change of layout, font, size, or control order.
- No change to the light theme beyond what is strictly needed for the minimum contrast.
- Do not change business logic, the database, the scanner, or the watcher.
- No hard-coded colors outside the ThemeManager (no scattered Color.FromArgb in forms).
- Do not refactor beyond what is necessary.


DELIVERABLE

1. Discovery report (FOUND/MISSING, with paths).
2. List of created and changed files and a summarized diff.
3. Clean build with the absolute path of the csproj: 0 errors, no new warnings.
4. dotnet test result with counts.
5. Notes for the maintainer. Wait for approval before committing.


MANDATORY TESTS (in `Tests\SkillMonitor.Tests`; each must FAIL if the logic is inverted)

- Contrast: for each theme, the WCAG ratio between LinkText and the real control background >= 4.5; StatusBarText >= 4.5; disabled state >= 3. Implement the contrast-ratio function in the test and prove that a dark blue (#0000EE) on the dark background FAILS.
- MiddleEllipsis: a path that fits stays unchanged; a long path keeps the whole file name and includes "..."; never returns something wider than maxWidth (with a deterministic fake measurer); a giant name is truncated at the end of the name; a minimum width does not throw; empty and null strings are handled.
- Theme toggle: after ThemeManager.Apply(Dark) and Apply(Light), the link and status colors change to the matching theme tokens (the test fails if the application ignores the theme).
- The link click/action receives the FULL path, not the shortened one.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] "No item selected" and "Original path" legible in dark (>= 4.5:1)
- [ ] Light theme visually unchanged
- [ ] Long path shortened in the middle, file name preserved, tooltip with the full path
- [ ] No hard-coded color outside the ThemeManager
- [ ] Build 0 errors and tests green (or a failure with a known reason, reported)
- [ ] No new NuGet package, no commit/push/deploy, app not run
