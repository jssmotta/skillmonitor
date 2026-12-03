CURSOR PROMPT - Port the UI of the current project to .NET MAUI using Telerik UI for .NET MAUI

MODE: autonomous agent, end to end. Do NOT pause for human approval between steps. The only reason to stop early is a blocker found in Step 1 (see "Blockers"); in that case make NO code changes and print the report.

CONFIGURATION (edit here if needed)
- TARGET PLATFORMS: Windows (required). Android, iOS and Mac Catalyst are OUT OF SCOPE unless this line is changed to include them. Do not add other platform heads on your own.
- SOURCE UI: the existing desktop UI of the current project (for example Windows Forms). It stays in place; the MAUI app is added next to it.

SCOPE
Work only inside the current workspace/repository. Do not read or modify anything outside it (the only exception is the temp folder used in Step 0). Locate the projects yourself in Step 1.

GOAL
Create a .NET MAUI application that reproduces the existing application's screens and behavior using Telerik UI for .NET MAUI controls for EVERY visual element that has a Telerik equivalent. A standard .NET MAUI control is allowed ONLY where you have verified in the official Telerik documentation that no equivalent exists, and you must cite the documentation page you checked in the report. The existing application is NOT removed or modified in behavior.

NON-NEGOTIABLE: FULL COVERAGE
- Everything visual must be converted, not just the easy parts.
- MAIN TABS (mandatory, named product control): the app's primary tab strip and its pages MUST use the official Telerik UI for .NET MAUI control **`RadTabView`** with **`TabViewItem`** children (namespace `telerik` / `Telerik.Maui.Controls`), exactly as documented at https://www.telerik.com/maui-ui/documentation/controls/tabview/overview and https://www.telerik.com/maui-ui/documentation/controls/tabview/getting-started. This is the original Telerik TabView product — not a lookalike.
  FORBIDDEN for the main tabs: `TabbedPage`, `Shell` tab bar / flyout tabs, `NavigationPage` tab tricks, CommunityToolkit tabs, hand-built strips (`HorizontalStackLayout` of buttons, custom `ContentView` tab headers, segmented control used as the main tab host, or any non-Telerik tab container).
  REQUIRED: each source tab becomes a `TabViewItem` (`HeaderText` = source tab title, same order); selection via `SelectedIndex` / `SelectedItem` / `SelectionChanged`; header position/styling via RadTabView APIs (`HeaderPosition`, templates/styles from the Telerik theme) — do not reinvent the header outside RadTabView.
- "KEEP", "DEFERRED" and "conditional on" are NOT allowed as a way to avoid converting a control that has a Telerik equivalent. Leaving the tabs or any other visible control unconverted is a failure of this task. The only allowed exceptions are: (a) no Telerik equivalent exists (verified, cited); (b) custom-painted drawing code, whose drawing is re-implemented per the mapping below.
- The work is NOT finished, and you must NOT say it is finished, until the Coverage Audit in Step 5 passes with zero violations. Texts, tab/navigation order, keyboard shortcuts, menu items, tooltips, validation and data flow must match the source. The look may differ only because of MAUI and the Telerik theme.

ABSOLUTE RULES
- This repository is PUBLIC. Never add to it: Telerik binaries or .nupkg files, license keys, license files, NuGet feed credentials, tokens, machine-specific paths or user names. Package references only.
- Do NOT commit, push, tag, publish or deploy. Leave all changes uncommitted.
- Do NOT change business logic, data access, file formats or public APIs. Moving non-UI code into a shared class library (Batch 0) is allowed only as a pure move: same code, same behavior, same tests passing. Any other change to non-UI code is a deviation and must be reported.
- No new dependencies other than the Telerik UI for .NET MAUI packages (and their transitive dependencies) and the packages the MAUI project template itself requires. If the repository already uses an MVVM library, reuse it; otherwise write a minimal ObservableObject/RelayCommand yourself instead of adding a package.
- Never print, log or copy license keys or feed credentials. If a license file is needed locally for the build, make sure it is listed in .gitignore and only report whether it exists (yes/no).
- Do not remove or weaken any existing test.
- Do not install SDKs, workloads or machine-level tools. If a required workload or SDK is missing, that is a blocker (see Step 1).
- If you see MSB3026/MSB3027 (locked file), only report it. Do NOT kill processes.

STEP 0 - SAFETY COPY AND BASELINE
Before any change, create a zip of the solution folder (excluding bin and obj) at %TEMP%\<SolutionName>_pre_maui_<yyyyMMdd_HHmmss>.zip and print its path. The working tree may already contain uncommitted work; do not assume it is clean and do not reset or revert anything you did not change. Record the baseline: number of tests and number passing before any change.

STEP 1 - DISCOVERY (print the report, then continue unless a blocker is found)
1. Solution and projects: the .sln, the desktop UI project(s), non-UI projects (libraries, services, data access) and the test project(s). Identify where the business logic and presentation logic live: inside the UI project (code-behind) or in separate libraries.
2. Target framework(s) in use, and the newest .NET version that BOTH .NET MAUI and Telerik UI for .NET MAUI support. Use the solution's current .NET version for the new projects if both support it; otherwise use the newest supported by both and report why.
3. Tooling: is the MAUI workload installed (dotnet workload list) and can a Windows MAUI head be built on this machine? Is Telerik UI for .NET MAUI already referenced anywhere? If not, verify in the official Telerik documentation the exact package id(s), required initialization (for example the extension method called in MauiProgram), theming approach and license handling for the version you will use. Do not guess package ids or API names.
4. Feed/license: whether the official Telerik NuGet feed is reachable and a license is available locally (yes/no only, no secrets).
5. UI inventory: every screen, dialog and custom control of the source UI, with the controls each uses and the files involved. Identify custom-painted controls (charts, canvases) and whether their geometry/hit-testing logic is separable from the drawing code.
6. Behavior inventory (do this before changing anything): for each screen list tab/navigation names and order, every context menu and command (items, order, separators, enabled/visible rules, shortcut keys), status bar texts and counters, grid columns/sorting/selection/double-click/Enter handling, row/cell coloring rules, tooltips, link-like text and its click behavior, text truncation rules, filters and combo semantics, keyboard navigation, drag and drop, theme/dark-mode handling, persisted UI state (column widths, window position, preferences), background work and UI-thread marshalling (Invoke/BeginInvoke, timers, file system watchers).
7. Platform-specific code in non-UI projects that would not work in a MAUI Windows app, if any.

Print:
=== Discovery: MAUI port ===
Projects          : UI / non-UI / tests
Logic location    : separate libraries | inside UI project (coupling level)
Target framework  : source ... / chosen ... / MAUI+Telerik supported: yes/no
MAUI workload     : installed (yes/no), Windows head buildable (yes/no)
Telerik MAUI      : package ids/versions (from official docs), init call, themes available
Feed/license      : feed reachable (yes/no), license available (yes/no), license file git-ignored (yes/no)
Screens           : list with controls used
Custom controls   : list + separable logic (yes/no)
Baseline tests    : total / passing
=========================================

Blockers (stop, change nothing, report): no desktop UI project found; MAUI workload missing or a Windows MAUI head cannot be built; no .NET version supported by both MAUI and Telerik UI for .NET MAUI; restore of the Telerik packages fails because of feed or license (report the error text without credentials).

STEP 2 - MAPPING (print the table, then apply it)
Every row must say MIGRATE or NO-EQUIVALENT (with the cited documentation page). KEEP and DEFERRED are not valid for controls that have a Telerik equivalent. Verify each Telerik control name in the official docs before using it. Default mapping:
- Main window / forms -> a single `ContentPage` (or `NavigationPage`/`Window` host) that CONTAINS `RadTabView` as the main chrome for multi-tab apps. Shell is allowed only as a non-tab shell host if needed; NEVER use Shell tabs for the source's main tab strip. Dialogs -> modal pages or DisplayAlert/DisplayPromptAsync.
- Tab control -> **`RadTabView` + `TabViewItem`** (official Telerik TabView), MANDATORY. Cite https://www.telerik.com/maui-ui/documentation/controls/tabview/getting-started in the mapping table. Preserve tab order, names, per-tab header styling (`HeaderText` / header templates / theme) and selection events (`SelectionChanged`, `SelectedIndex`). Any other tab host for the main tabs is a VIOLATION.
- Button/CheckBox/RadioButton/Label/text input/ComboBox/spin/date inputs -> the Telerik equivalents when they exist, otherwise the standard MAUI controls, preserving semantics (default selection, editability, input restrictions).
- Data grids -> Telerik DataGrid; plain lists -> CollectionView or the Telerik list control. Preserve columns/headers, widths and order, sorting, selection mode, double-click (TapGestureRecognizer with 2 taps) and Enter handling, coloring rules, truncation with full-text tooltip/automation text, and performance with the largest data set the app handles (virtualization on, avoid per-cell heavy templates).
- Tree views -> Telerik TreeView; preserve lazy/bulk population, expand/collapse state, selection and context menu.
- Context menus/menus/toolbars -> MenuFlyout/ContextFlyout (Windows) and MenuBar/toolbar items; same items, order, separators, enabled/visible logic and shortcut keys (KeyboardAccelerators). If Telerik has no equivalent, use the standard MAUI mechanism and say so.
- Status bar -> a bound footer area with the same texts and counters.
- Charts/custom-painted controls -> if drawing is WinForms/GDI specific: reuse the pure geometry/hit-test logic as is (shared library) and re-implement only the drawing with Microsoft.Maui.Graphics (GraphicsView + IDrawable) preserving colors, legend, tooltips and click behavior; prefer the Telerik chart control when it reproduces the same behavior, and justify in the report whichever you choose. Charts must be ported in this run, not left for later.
- Message boxes and common dialogs -> DisplayAlert/DisplayActionSheet and the MAUI FilePicker/FolderPicker equivalents.
- Theme -> light/dark through MAUI AppTheme and Telerik theme resources, with the same switching behavior as the source (user toggle and/or system).

STEP 3 - ARCHITECTURE AND FOUNDATION
1. Batch 0 (only if Discovery says business/presentation logic is inside the UI project): extract it into a platform-neutral class library (plain .NET, no MAUI or WinForms reference) as a pure move, update the existing UI project to reference it, and prove the baseline tests and the existing app still pass unchanged. If the coupling is too deep to move safely in this run, do the part that is safe, list the rest as DEFERRED, and have the MAUI app reference only what it can.
2. Create the MAUI app project (Windows head only per CONFIGURATION), with MVVM: pages/XAML views in the MAUI project; ViewModels in a platform-neutral class library so they can be unit tested; services behind interfaces registered in MauiProgram with dependency injection. No logic in code-behind except pure view concerns.
3. Add the Telerik packages and initialization exactly as the official docs for the chosen version require. Never write secrets into the repository. If the repository documents its build setup (README or similar), add a short note that building the MAUI app requires a valid Telerik UI for .NET MAUI license and access to the Telerik NuGet feed, WITHOUT any key or credential.
4. Theming: one place defines the light/dark resource dictionaries and the Telerik theme selection. Pure logic (theme selection, token -> color mapping) is testable and has no UI dependency. Text on its background must be at least 4.5:1 contrast (WCAG AA) in every supported theme; add a test that computes the ratio for every text/background pair the app defines.
5. UI-thread rules: replace Invoke/BeginInvoke/timers/watcher callbacks with MainThread/Dispatcher marshalling with the same ordering and cancellation behavior.
6. Persisted state: keep the same files/format where the source persists state; use MAUI Preferences/FileSystem only for new MAUI-specific state, and never write outside the locations the source already uses without reporting it.
7. Add the new projects to the solution. Do not remove or rewire the existing desktop UI project.

STEP 4 - PORT IN BATCHES
 Batch 1: shell/navigation, theme, app lifetime, dependency injection, the simplest screen end to end (proves the architecture builds and runs).
 Batch 2: remaining simple screens and dialogs.
 Batch 3: grids/lists with their menus, sorting, selection and coloring.
 Batch 4: trees and remaining complex screens.
 Batch 5: charts/custom-painted views and final parity pass.
After EACH batch build every affected project, including the Windows MAUI head, and run the full test suite. Up to 6 fix iterations per batch; read the actual compiler/test errors and the Telerik documentation before each retry. If a batch is still not green after 6 iterations, restore only that batch's files to their pre-batch state (from your own copy, not git reset), mark it FAILED with the exact errors, and continue with the next batch. A FAILED batch is an incomplete migration and must be reported as such in the final report (never as done). Never leave a screen half-ported: it must build, pass its tests and match the inventoried behavior, or be absent and listed as FAILED.

STEP 5 - COVERAGE AUDIT (mandatory, last step; do not skip)
1. Scan every XAML and C# file of the MAUI project(s) and list each visual control type actually used, with counts.
2. For each type print: TELERIK | NO-EQUIVALENT (cite the official docs page checked) | LAYOUT-ONLY (Grid, StackLayout, ScrollView, Border and other pure layout containers) | VIOLATION.
3. VIOLATION = a standard MAUI control that has a Telerik equivalent in the official documentation (for example tabs, buttons, text/numeric/date inputs, combo/dropdown, check/radio, data grid, tree, lists where the Telerik list/grid fits, charts). Especially: any main-tab host that is not `RadTabView`/`TabViewItem` is an automatic VIOLATION even if it "looks like tabs". Fix every violation, rebuild, retest, and rerun the audit. Repeat until zero violations or until you can prove with a cited page that the equivalent does not exist or cannot reproduce the source behavior; in that case reclassify it as NO-EQUIVALENT with the reason.
4. Also confirm the source screens list from Discovery maps 1:1 to MAUI pages/tabs: print the table source screen -> MAUI page -> status (DONE | FAILED). Any FAILED row means the migration is incomplete.
5. Print the final audit table in the report.

BEHAVIOR TO PRESERVE
Everything in the Step 1 behavior inventory, verified one by one (do not assume). Also: no clipped text or controls at 100%, 125% and 150% scaling and in a resizable window; keyboard-only navigation works for the main flows; no noticeable slowdown with the largest data set the app handles.

TESTS (mandatory)
- All baseline tests stay green. Edit an existing test only where it references a type that was moved, and say which.
- ViewModel unit tests that must FAIL if the logic is inverted: commands (enabled/disabled rules, per-screen menu eligibility), filters and sorting, selection and counters, status texts. Every positive case needs a negative one; a test that passes for any input is wrong.
- Theme tests: contrast >= 4.5:1 for every pair in every theme; dark flag -> dark theme, light flag -> light theme.
- Do not build a fragile UI automation harness. If a screen cannot be verified headlessly, say so in the report.

VERIFICATION (actually run)
1. Build the whole solution and the Windows MAUI head (absolute paths or the .sln): 0 errors and no new warnings from your changes.
2. Run the test suite: report total and failures versus the baseline.
3. If the MAUI app can be launched in this environment, start it, confirm it reaches the first screen without an unhandled exception, then close it; if not, say so.
4. Run git status: confirm no license file, key, credential, secret, Telerik binary or .nupkg was added, and that the only package changes are Telerik/MAUI template packages.

DELIVERABLE
1. Discovery Report and the final mapping table with MIGRATE/NO-EQUIVALENT per row.
2. Path of the safety zip.
3. Summary by batch (projects/files created or changed) and the package references added.
4. Build and test output with counts versus the baseline.
5. The final Coverage Audit table (Step 5) with zero violations, plus the source-screen -> MAUI-page table; list every FAILED batch or screen and its exact errors.
6. Behavior checklist: for each inventory item, verified by test / verified by code reading / NOT verifiable without running the UI.
7. A short manual smoke-test list (concrete clicks) for what could not be verified.
8. Notes: deviations, Telerik theme chosen and why, controls without a Telerik equivalent, differences in behavior caused by MAUI (for example context menus, double-click, file access), licensing observations (no secrets).

CHECKLIST
- [ ] Safety zip created and path printed; baseline recorded
- [ ] Discovery done; no blocker, or stopped with zero code changes
- [ ] Telerik package ids, init call and control names verified in official docs, not guessed
- [ ] No secret, license file, Telerik binary or machine-specific path in the repository
- [ ] Existing desktop app untouched in behavior and still builds
- [ ] Business logic moved (if at all) as a pure move; baseline tests green
- [ ] ViewModels in a platform-neutral library, unit tested
- [ ] Contrast >= 4.5:1 tested in every theme
- [ ] Main tabs use official Telerik `RadTabView` + `TabViewItem` only (docs: maui-ui TabView); no TabbedPage, Shell tabs, or hand-built strip
- [ ] Coverage Audit has zero VIOLATIONs; every source screen maps to a DONE MAUI page
- [ ] Each batch green before the next; failed batches restored and reported as incomplete
- [ ] Only the configured platform head exists
- [ ] Nothing outside the workspace read or modified
- [ ] No commit, push or deploy
