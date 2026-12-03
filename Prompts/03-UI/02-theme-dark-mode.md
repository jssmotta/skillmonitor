UI PROMPT 2 - Skill Monitor: ThemeManager and Dark mode

Run order: 6 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of any existing UI beyond what this prompt describes. The LIGHT theme remains the default and must stay visually identical to today.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Source in `src\SkillMonitor`, tests in `Tests\SkillMonitor.Tests`.
- Already executed: Initial 1-2, Feature 1 (Risk view), UI 1 (Tree Skills), Feature 2 (token estimates). If the Risk view or the Tree Skills tab does not exist, stop and report in the Discovery.
- The control that lets the user switch themes (a "Dark mode" checkbox) is added by the next prompt (Info tab). This prompt creates the ThemeManager, the persistence, and the coverage; until the checkbox exists, the theme is switched by the Settings key.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

Locate the project in `src\SkillMonitor`. Read the existing code and follow its patterns.

=== Discovery: ThemeManager and Dark mode ===
csproj : FOUND (path) | MISSING
SkillTabsControl, SkillGridControl, SkillDetailControl, SkillEditorControl, SkillDiffControl, SkillStatusBarControl, SkillRiskControl, Tree Skills tab : FOUND (paths) | MISSING
Settings table/methods : FOUND (path)
Tray context menu : FOUND (path)
Where the app instantiates MainForm and what runs before it is shown : FOUND (path)
Count of uses of fixed colors (Color.*, ColorTranslator, SystemColors) per file : [list with count]
Test project : FOUND (path)
===================================
If the csproj or items from earlier prompts are MISSING, stop and report.


SCOPE

B1. ThemeManager

1. Enum Theme { Light, Dark } and a single ThemeManager with: current theme, palette (background, text, panel, border, grid header, selection, highlight, warning, diff added/removed colors, risk badge colors, pie chart palette), a ThemeChanged event, and a recursive Apply(Control root) method. A SetTheme(Theme) method applies, raises the event, and persists.
2. Controls created later (ControlAdded) also receive the theme automatically.
3. Light theme: uses exactly the system colors (SystemColors) and styles the app uses today. Do not introduce new light colors. The visual result of the light theme must not change.
4. Dark theme: dark background (not pure black), light text with a minimum contrast of 4.5:1 for normal text, discreet borders, visible selection.
5. The pie chart palette (used by a later prompt) must have at least 12 colors that are distinguishable from one another in both light and dark themes.

B2. Persistence and activation

1. Store in the Settings table (SQLite) the key "Theme" with the value Light or Dark. Default: Light when the key does not exist.
2. Load and apply the theme at startup, BEFORE showing MainForm (no "flash" of light and then dark).
3. Activation control: provided by the next prompt (Info tab). Here, expose what it needs (ThemeManager.Current and SetTheme) and cover everything below so that switching the theme applies instantly across the app, including tabs that have not been opened yet.

B3. Coverage (everything below must respect the theme)

- Window title bar: DwmSetWindowAttribute with DWMWA_USE_IMMERSIVE_DARK_MODE (attribute 20; fallback 19 for older builds). Fails silently if not supported.
- TabControl: own drawing of the tab headers and the area background (the standard TabControl does not accept a dark theme).
- DataGridView (all grids): background, header (EnableHeadersVisualStyles = false in dark), rows, alternating rows if they exist, selection, GridColor. Keep the bold of pending items and keep the icons/markers legible in both themes. Scroll bars: try SetWindowTheme(handle, "DarkMode_Explorer", null) as best effort, without breaking if it fails.
- TreeView of the Tree Skills tab (background, text, LineColor, selection).
- Editor (multiline TextBox), the diff RichTextBox (added and removed backgrounds in dark versions with legible text; keep the "+" and "-" prefixes and line numbers), buttons, checkboxes, ComboBox, labels, splitters, panels.
- SkillStatusBarControl (StatusStrip), the tray context menu (renderer with theme colors), and ToolTips.
- SkillRiskControl (risk badge with theme colors, keeping the level TEXT).
- Replace the fixed colors of the controls created by earlier prompts with ThemeManager tokens. For the fixed colors that already exist in the app (list from Discovery), change only where necessary for the dark theme to work, without altering the look of the light theme.
- The Windows MessageBox is not themeable: leave it as it is.
- Rule for all future controls: take colors from ThemeManager tokens, never fixed colors.


RESTRICTIONS

- One control per responsibility; MainForm stays thin.
- No hard-coded paths; no new packages.
- Do not change the scanner, watcher, archiving, editor, or diff beyond what is necessary to apply the theme.
- Do not refactor beyond what is necessary.
- Tests (in `Tests\SkillMonitor.Tests`): default theme is Light when the key is missing; persistence round trip of the "Theme" key; contrast >= 4.5:1 for every text/background token pair of the dark palette; the pie palette has >= 12 pairwise-distinct colors in both themes; a theme switch raises ThemeChanged exactly once and applies the new palette; a control added after the switch receives the theme. Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path): 0 errors and 0 new warnings. Output of dotnet test.
4. Report of the fixed colors that remain (file and reason) after this prompt.
5. Notes for the maintainer (decisions made, known limitations of the dark theme in WinForms). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Default theme Light, visually identical to the current one
- [ ] Theme applied before showing MainForm; persisted in Settings
- [ ] All controls listed in B3 covered, including tabs that were not opened yet
- [ ] Minimum contrast 4.5:1 in dark
- [ ] Pie palette with at least 12 distinguishable colors
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
