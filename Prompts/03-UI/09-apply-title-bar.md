UI PROMPT 9 - Skill Monitor: use the SkillMonitor.Controls title bar (tray icon blinking in the bar)

Run order: 18 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the UI beyond what this prompt describes. Close (X) keeps only hiding to the tray; the form still NEVER opens by itself.
- Do NOT install new NuGet packages.
- Do NOT change or implement blinking of the taskbar icon (Form.Icon): that already works and stays as it is.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor` (app in `SkillMonitor\SkillMonitor.csproj`), tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- UI prompt 8 already created in SkillMonitor.Controls: ChromeForm, TitleBar, TitleBarStyle (FromSystemColors and Dark), IIconSource/StaticIconSource, and the UseCustomChrome property. If any of these does not exist, stop and report.
- Decisions: Windows 11; 48 DIP bar; light theme = SystemColors; dark theme = black slightly different from the body, white text and icons; the icon on the left repeats the round tray icon, including blinking; room for "?" already exists in the library and stays OFF for now (ShowHelpButton = false).
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: apply title bar ===
ChromeForm, TitleBar, TitleBarStyle, IIconSource in SkillMonitor.Controls : FOUND (paths)
MainForm (current base class, docked controls, the FormClosing that hides, minimize handlers) : FOUND (path)
TrayIconService: how the round icon is drawn (GDI+), states (gray/green, red, dark red), blink timer, and tooltip : FOUND (path)
ThemeManager (Dark palette, ThemeChanged event, the current code that darkens the title bar through DwmSetWindowAttribute) : FOUND (path)
Where the app instantiates MainForm and when the theme is applied before showing : FOUND (path)
SqliteSettingsProvider (how to create a setting with a seed) : FOUND (path)
Test project : FOUND (path)
===================================
If MainForm or TrayIconService is MISSING, stop and report.


SCOPE

1. MainForm now inherits from ChromeForm. Same title, same minimum size, same controls (SkillTabsControl Dock Fill, SkillStatusBarControl Dock Bottom). No control may end up under the bar; confirm the docking order.

2. Tray icon source (single source of truth)
   - Extract from TrayIconService the drawing of the round icon into a reusable renderer that draws at ANY size in pixels (sharp; without stretching the 16 px one) for a given state (gray/green fixed, red, dark red).
   - The tray and the bar use the SAME state and the SAME existing blink timer. Forbidden to create a second blink timer.
   - New adapter (e.g. TrayIconSource : IIconSource) that returns the image of the current state at the requested size and raises Changed whenever the tray icon state changes (including every blink toggle). It may fire off the UI thread (the library already marshals).
   - Assign the adapter to MainForm.TitleBarIconSource. No visual or behavior change of the tray icon (same colors, same rhythm, same tooltip).
   - No leaks: the caller disposes each Image returned (the library disposes its own); no leftover GDI handles (check the GetHicon/DestroyIcon usage in the existing TrayIconService).

3. Theme
   - The ThemeManager delivers the TitleBarStyle to MainForm: LIGHT theme = TitleBarStyle.FromSystemColors(); DARK theme = the dark style (use TitleBarStyle.Dark or derive one from the app palette, keeping: black slightly different from the window body, white text and icons, contrast >= 4.5:1). Apply at startup BEFORE showing the form and on every ThemeChanged, with the app open.
   - The current code that darkens the native title bar through DwmSetWindowAttribute (UI 2) is NOT removed: it is used ONLY when the custom bar is turned off (item 4). With the custom bar on, it does not run.

4. Safety switch
   - New setting UseCustomTitleBar (default true) in the SqliteSettingsProvider (with seed and property). No UI.
   - Read at startup, BEFORE the MainForm handle is created, and passed to ChromeForm.UseCustomChrome. With false: the form uses the native frame and the previous behavior (including darkening the native bar in the dark theme).
   - The decision lives in a pure function (e.g. ChooseChromeMode(settingValue)) that is testable.

5. Help button: ShowHelpButton stays false. No help behavior is created now. The room and the hook (HelpClicked) already exist in the library.

6. Preserved behavior
   - The Close button (and Alt+F4) keeps going through the existing FormClosing, which only hides the form (the app stays in the tray); "Exit" from the tray really quits.
   - Minimize, opening from the tray icon/double-click, from the toast, and from the "Open" menu item continue as today.
   - Dialogs and secondary windows (rename, confirmations) stay native.
   - The status bar, the colored tabs, and the content do not change.


RESTRICTIONS

- Do not change SkillMonitor.Controls (if something is missing in the library, report it instead of changing it; library fixes become a prompt of their own).
- Do not change the scanner, watcher, grids, editor, diff, Risk, Downloads, Info, Time-line, the context menu, or the tray rules beyond extracting the renderer.
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`; no real window):
  1. Icon renderer: produces a bitmap at the requested size (16, 24, 32, 48 px) with the correct color for each state; the same colors as before for the tray.
  2. Icon adapter: raises Changed when the state changes and does NOT raise when it does not change; returns the image of the current state; the bar blink uses the same signal as the tray blink (with fake timer/state: a single toggle -> a single Changed).
  3. Disposal: returned images are disposable without leaks (Dispose counter with a fake factory).
  4. ThemeManager -> bar style: light uses SystemColors; dark has a background different from the body, white text, and contrast >= 4.5:1; a theme switch produces the new style.
  5. ChooseChromeMode: true -> custom; false -> native; missing value -> custom.
  Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output of SkillMonitor and the full dotnet test output (absolute paths): 0 errors, 0 new warnings, tests green.
4. Confirmation that the blink timer is still single and that there are no GDI handle leaks at the changed points.
5. Visual validation checklist for the maintainer: the checklist from UI prompt 8 applied to Skill Monitor, plus: the bar icon blinks in sync with the tray icon; switching light/dark with the app open; X hides to the tray; setting UseCustomTitleBar = false returns to the native title.
6. Notes for the maintainer. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change; UI prompt 8 confirmed
- [ ] MainForm inherits from ChromeForm; nothing overlaps the bar
- [ ] A single renderer and a single blink timer (tray and bar in sync)
- [ ] Tray icon unchanged (colors, rhythm, tooltip); no handle leaks
- [ ] Light = SystemColors; dark = slightly different black, white text and icons
- [ ] Dark-bar code through DWM preserved only for the native mode
- [ ] UseCustomTitleBar (default true) works as a safety switch
- [ ] ShowHelpButton off; no help behavior
- [ ] X only hides; form never opens by itself; taskbar icon untouched
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
