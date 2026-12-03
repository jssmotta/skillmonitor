UI PROMPT 5 - Skill Monitor: create the SkillMonitor.Controls library (colored tab control) and use it in the app

Run order: 12 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run any application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.
- Do NOT change the behavior of Skill Monitor beyond the visual of the tabs. Tab content, order, tab-switch events, shortcuts, and what each tab does stay the same.


CONTEXT

- Today the app uses the standard TabControl with the own dark drawing from UI 2 (ThemeManager). The goal is a distinctive tab look: each tab has its own pastel color, a slanted/rounded tab shape, and the selected tab highlighted with a color stripe. This control lives in a separate class library, `SkillMonitor.Controls`, so it stays decoupled from the app.
- Projects: app `src\SkillMonitor\SkillMonitor.csproj`, tests `Tests\SkillMonitor.Tests\SkillMonitor.Tests.csproj`. The new library goes in `src\SkillMonitor.Controls\SkillMonitor.Controls.csproj`. Confirm in Discovery.
- Library v1 scope: ONLY the colored tab control and what it needs to work. Do not move ThemeManager or other utilities into it.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE creating or changing any file)

=== Discovery: SkillMonitor.Controls ===
SkillMonitor.csproj properties (TargetFramework, UseWindowsForms, Nullable, LangVersion, Version) : FOUND
Solution file and project layout : FOUND (paths)
SkillTabsControl and the current dark tab drawing code (from UI 2) : FOUND (paths)
Code that reacts to a tab switch (Selecting/SelectedIndexChanged: Info, Tree, etc.) : FOUND (paths)
ThemeManager and how it applies the theme to the TabControl : FOUND (path)
Test project : FOUND (path)
===================================
If SkillTabsControl is MISSING, stop and report.


VISUAL SPECIFICATION (this is the source of truth for the look)

- Tab strip: tabs are laid out left to right with a 2 DIP gap. Each tab is a rounded-top shape with slightly slanted sides: top corner radius 8 DIP, the side edges lean outward by 10 DIP toward the bottom. Tab height 32 DIP; horizontal text padding 14 DIP. All metrics scale with DeviceDpi.
- Unselected tab: a FADED version of the tab color (blend 55% tab color + 45% strip background), top edge offset 3 DIP lower than the selected tab.
- Hovered unselected tab: blend 75% tab color + 25% strip background.
- Selected tab: FULL tab color, plus a 3 DIP accent stripe along the bottom edge in a darker shade of the tab color (tab color darkened by 35%, same hue). Text in semibold.
- Keyboard focus: a thin dotted focus rectangle inset 4 DIP inside the selected tab while the control has focus.
- Font: Segoe UI 9 pt (scaled).
- The tab strip background, the page border, and the neutral colors come from the style object (see ColorTabStyle below).
- Default pastel palette (light base values). Hosts may use these or their own:
  Yellow #FFE699, Blue #A9CCF5, Green #B7E1B5, Lilac #D2C0EE, Salmon #F6B8B0, Peach #FAD0A5, Teal #A8DDE0, Alert red #F2A5A5.
  Default color for a tab with no color defined: gray #D0D4DA.


SCOPE

1. Create the SkillMonitor.Controls class library following the layout of the repository (`src\SkillMonitor.Controls\SkillMonitor.Controls.csproj`).
   - Same TargetFramework and properties as SkillMonitor.csproj, UseWindowsForms = true.
   - Root namespace SkillMonitor.Controls (put the controls directly in that namespace).
   - The library MUST NOT reference the app, SQLite, or any package.
   - Add it to the solution.

2. ColorTabControl in the library
   - Implement the visual specification above. Prefer deriving from TabControl (owner-drawn); use a custom control only if the standard TabControl cannot do it, and in that case reproduce the API the app uses.
   - Preserve the TabControl API for the existing code (TabPages, SelectedIndex, SelectedTab, Selecting, SelectedIndexChanged, Dock/Anchor), so that the app code that reacts to a tab switch keeps working without any change in behavior.
   - Color per tab: a simple API for the host to set the color of each tab at any time (for example SetTabColor(TabPage, Color) or a ColorTabPage subclass with a TabColor property); changing the color or the title of a tab at runtime repaints the strip correctly (a later prompt relies on this). A tab with no color uses the default color.
   - Style: the host provides the neutral colors through a simple type of the library (for example `record ColorTabStyle(Color StripBack, Color PageBack, Color Border, Color TextOnTab, Color SelectedTextOnTab, Color Underline)`) and calls ApplyStyle(ColorTabStyle). The library does not know the app's ThemeManager.
   - Text on a tab: minimum contrast of 4.5:1 against the actually drawn fill (faded, hover, and selected fills); choose light or dark text automatically by computing the contrast.
   - Drawing without flicker (double buffered), anti-aliasing, scaled by DPI (DeviceDpi); the tab strip area and the page border are coherent with the style.
   - Keyboard and accessibility: Ctrl+Tab / arrows / focus as in the standard TabControl; the selected tab is announceable (accessible name equals the tab text).
   - If the number of tabs does not fit the width, use the standard TabControl arrow scrolling.

3. Use it in Skill Monitor
   - Add a ProjectReference from SkillMonitor.csproj to SkillMonitor.Controls.csproj.
   - In SkillTabsControl, replace the TabControl with ColorTabControl, keeping the same titles and the same order: Check new items, Items by Folder, Search, Tree Skills, Info.
   - Colors per tab: Check new items = Yellow, Items by Folder = Blue, Search = Green, Tree Skills = Lilac, Info = Salmon.
   - The app's ThemeManager now delivers a ColorTabStyle (light and dark) to the ColorTabControl on every theme change, and stops drawing tabs by itself. Remove the tab drawing code from UI 2 that ends up unused (only that code).
   - As an explicit request, the tabs change look in the LIGHT theme too (same colored style). The rest of the light theme stays identical to the current one.
   - No change in tab content, events, and update rules when activating a tab (Info recalculates on activation, Tree Skills, etc.).

4. Build output: verify that the app's build output contains SkillMonitor.Controls.dll next to the executable (the project reference copies it). Report it.


RESTRICTIONS

- No package. No hard-coded paths. Do not refactor beyond what is necessary.
- Do not create another library and do not move utilities yet.
- Tests (in the existing `Tests\SkillMonitor.Tests`; pure library logic only): contrast calculation and automatic text choice (>= 4.5:1 for ALL palette colors, for selected, unselected, and hover fills, in light and dark styles); faded color derivation (different from the full color, same hue); tab geometry (rectangles/points for N tabs and widths, no invalid overlap, DPI scaling at 96/120/144/192); and color-per-tab mapping (defined, default). Each test must fail if the logic is inverted. The GDI+ drawing itself is not tested.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output of SkillMonitor.Controls and of SkillMonitor (absolute paths): 0 errors and 0 new warnings. Full dotnet test output.
4. Result of the output check (item 4 of the scope).
5. Notes for the maintainer. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] SkillMonitor.Controls created in the repository layout, with no dependency on the app and no packages
- [ ] ColorTabControl follows the visual specification; TabControl API preserved
- [ ] Per-tab color set by the host (also at runtime); neutral style delivered through ColorTabStyle (the library does not know ThemeManager)
- [ ] Text contrast >= 4.5:1 on every fill, light and dark
- [ ] Skill Monitor uses ColorTabControl; same titles, order, and tab-switch behavior
- [ ] Old tab drawing code removed only if it became unused
- [ ] Build output contains SkillMonitor.Controls.dll
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
