CURSOR PROMPT - Migrate the WinForms visual components of the current project to Telerik UI for WinForms

MODE: autonomous agent, end to end. Do NOT pause for human approval between steps. The only reason to stop early is a blocker found in Step 1 (see "Blockers"); in that case make NO code changes and print the report.

SCOPE
Work only inside the current workspace/repository. Do not read or modify anything outside it (no sibling repositories, no user folders other than the temp folder used in Step 0). Locate the WinForms project(s) yourself in Step 1; if the workspace has more than one WinForms project, migrate each one separately, one after the other, using the same steps.

GOAL
Replace the standard System.Windows.Forms visual controls with their Telerik UI for WinForms (RadControls) equivalents while keeping the application's behavior identical. The look may change only because of the Telerik application theme (Fluent / FluentDark or equivalent). Do not invent a second color layer on top of Rad grids/trees. Functionality, texts, tab order, keyboard shortcuts, menu items, tooltips, validation and data flow must not change.

ABSOLUTE RULES
- This repository is PUBLIC. Never add to it: Telerik binaries or .nupkg files, license keys, license files, NuGet feed credentials, tokens, machine-specific paths or user names. Package references only.
- Do NOT commit, push, tag, publish or deploy. Leave all changes uncommitted.
- Behavior-preserving migration only. Do NOT change business logic, data access, services, models, file formats or public APIs. If a non-UI file must change to compile, report it as a deviation.
- No new dependencies other than the Telerik UI for WinForms packages required by Step 3 (and their own transitive dependencies).
- Never print, log or copy license keys or feed credentials. If a license file is needed locally for the build, make sure it is listed in .gitignore and only report whether it exists (yes/no), never its content.
- Custom-painted controls (charts, canvases, owner-drawn surfaces with their own hit-testing) are KEPT as they are. Only make sure their host and colors still work with the new theme.
- Tabs / guias are NOT "custom-painted" and are NOT optional. Any TabControl, and any project wrapper around tabs (colored tabs, custom tab strip, tab host UserControl, etc.), MUST be migrated to RadPageView. Do not KEEP or DEFER tabs just because they live in a shared library or a custom class name.
- Native Telerik colors for Rad data surfaces: RadGridView, RadTreeView and similar Rad list/grid controls MUST keep the colors from ThemeResolutionService (the chosen Telerik theme). Do NOT paint ThemePalette / SystemColors over their BackColor, ForeColor, TableElement, headers or selection. Do NOT force SystemColors.Window (or other system brushes) on Rad grids. Semantic row/cell colors that already existed (STRONG alert rows, risk badges, etc.) may stay; reset cells to theme defaults when the semantic rule does not apply. Do not apply Win32 NativeTheme/dark-control hooks on RadGridView/RadTreeView.
- If you see MSB3026/MSB3027 (locked file), only report it. Do NOT kill processes.
- Do not remove or weaken any existing test. Edit an existing test only where it references a control type that was migrated, and say which.

STEP 0 - SAFETY COPY
Before any change, create a zip of the WinForms project folder (excluding bin and obj) at %TEMP%\<ProjectName>_pre_telerik_<yyyyMMdd_HHmmss>.zip and print its path. The working tree may already contain uncommitted work; do not assume it is clean and do not reset or revert anything you did not change. Record the baseline: number of tests and number of passing tests before any change.

STEP 1 - DISCOVERY (print the report, then continue unless a blocker is found)
1. Solution and projects: find the .sln and every project that references System.Windows.Forms (UseWindowsForms or equivalent). Identify the WinForms app project(s) and the test project(s).
2. Target framework(s), platform target, and publish settings (single-file, trimming, ReadyToRun) that Telerik could affect.
3. Telerik status: is Telerik UI for WinForms already referenced anywhere (package ids, versions, nuget.config sources, license handling)? If yes, reuse exactly that version and approach. If no, use the official Telerik NuGet packages for the target framework (the UI for WinForms package family and its theme packages) from the official Telerik NuGet feed, configured in a way that keeps credentials out of the repository (user-level NuGet configuration or environment, never a committed secret). Verify the chosen version supports the project's target framework.
4. UI inventory: every System.Windows.Forms control type in use (forms, user controls, designer files, controls created in code), with counts and files. Include custom controls and everything inheriting from Control/UserControl. Explicitly list every tab host (TabControl, wrappers, page collections) with tab titles and order. State whether the UI is built in .Designer.cs files, in code, or both.
5. Theming today: any central theme/color class, light/dark mode switch, per-tab or per-state colors (including per-tab header colors), and every place that consumes them.
6. Window chrome: standard title bar (possibly with an immersive-dark-mode API) or custom chrome.
7. Behavior inventory: before changing anything, list the behaviors that the migration must preserve for each screen: tab names and order, every context menu (items, order, separators, enabled/visible rules, shortcut keys), toolbar/menu commands, status bar texts and counters, grid columns/sorting/selection/double-click/Enter handling, row/cell coloring rules, tooltips, link-like text and its click behavior, text truncation rules, filters and combo semantics, keyboard navigation, drag and drop, and any persisted UI state (column widths, window position).
8. Tests that reference WinForms control types or construct controls.

Print:
=== Discovery: Telerik migration ===
Projects          : WinForms app(s) + test project(s)
Target framework  : ... / Telerik supported: yes/no
Telerik present   : yes/no (versions)
Feed/license      : feed reachable (yes/no), license available locally (yes/no), license file git-ignored (yes/no)
Controls in use   : table (control type -> count -> files)
Custom controls   : list
UI built in       : Designer | code | both
Window chrome     : standard | custom
Baseline tests    : total / passing
=========================================

Blockers (stop, change nothing, report): no WinForms project found; the Telerik version does not support the project's target framework; restore of the Telerik packages fails because of feed or license (report the error text without credentials).

STEP 2 - MAPPING (print the table, then apply it)
Default mapping, adjusted only where Discovery shows a better choice. Every row must say MIGRATE, KEEP or DEFERRED, and KEEP/DEFERRED need a reason.
- Form -> RadForm ONLY if the current window chrome is standard and title bar behavior (drag, snap, dark mode, min/max/close) stays equivalent; otherwise KEEP Form and say why. Keeping Form does NOT excuse skipping tabs.
- TabControl / any tab host or tab wrapper (including project-specific colored-tab controls) -> RadPageView. REQUIRED MIGRATE. Preserve: tab count, titles, order, selection events, keyboard navigation between tabs, and per-tab header/page styling (recreate colors on RadPageView pages/items; do not drop colored tabs). If the wrapper lives in a referenced project inside the workspace, migrate the call sites and adapt or replace the wrapper so the UI uses RadPageView; do not leave SgTabControl/TabControl (or equivalent) as the runtime tab strip. KEEP/DEFER for tabs is allowed only after 3 failed fix iterations in Batch 2, with the batch restored and the reason reported.
- Button -> RadButton; CheckBox -> RadCheckBox; RadioButton -> RadRadioButton; Label -> RadLabel; TextBox -> RadTextBox; MaskedTextBox -> RadMaskedEditBox; ComboBox -> RadDropDownList (keep DropDownStyle semantics and default selection); NumericUpDown -> RadSpinEditor; DateTimePicker -> RadDateTimePicker.
- DataGridView -> RadGridView; ListView/ListBox -> RadListView/RadListControl only if the screen is a plain list. Preserve: columns/headers, widths and order, sorting, selection mode, double-click, Enter key, semantic cell/row coloring rules (only the rules that existed before — not a full ThemePalette repaint), text truncation and tooltips, link-style cells, and performance with the largest data set the app handles (use bulk update patterns). Default grid chrome/selection/headers = native Telerik theme colors.
- TreeView -> RadTreeView; preserve bulk population with begin/end update, node text, icons, expand/collapse state, selection and context menu. Default tree chrome = native Telerik theme colors (no ThemePalette overlay).
- ContextMenuStrip -> RadContextMenu; MenuStrip -> RadMenu; ToolStrip -> RadCommandBar; StatusStrip -> RadStatusStrip. Same items, order, separators, enabled/visible logic and shortcut keys.
- Panel/SplitContainer/FlowLayoutPanel/TableLayoutPanel -> KEEP unless a Rad equivalent is required for consistent theming; never change layout behavior.
- ToolTip -> KEEP unless a Rad equivalent is needed for readability in all themes.
- MessageBox/common dialogs (OpenFileDialog, FolderBrowserDialog) -> KEEP.
- Custom-painted controls -> KEEP (charts/canvases/owner-drawn only — not tab strips).

STEP 3 - FOUNDATION (one change set)
1. Add the Telerik package references as decided in Step 1. Never write secrets into the repository. If the repository documents its build setup (README or similar), add a short note that building requires a valid Telerik UI for WinForms license and access to the Telerik NuGet feed, WITHOUT any key or credential.
2. Centralize theming. If the project already has a theme/color class, it stays the single source of truth for non-Rad surfaces and for semantic tokens (links, warnings, STRONG rows, custom chrome); add one small bridge class that applies the matching Telerik built-in theme (light and dark if the app supports both) and switches at runtime without restarting the app. Pure logic (token -> color mapping, theme selection) lives in a testable class with no WinForms dependency. If the project has no theming, apply one Telerik theme consistently at startup through the same bridge. Never double-paint RadGridView/RadTreeView with both the Telerik theme and ThemePalette face colors.
3. Keep or establish contrast: text on its background must be at least 4.5:1 (WCAG AA) in every supported theme. Add a test that computes the contrast ratio for each text/background pair the app defines and fails below 4.5.
4. Make sure window chrome, custom-painted controls and any dark-mode handling keep working with the new theme.

STEP 4 - MIGRATION IN BATCHES
Order by risk, one batch at a time, adapting batch contents to what Discovery found:
 Batch 1: simple controls on all screens (buttons, check/radio boxes, labels, text inputs, combos, status bar) + theme bridge wiring.
 Batch 2: REQUIRED — migrate every tab/guia host to RadPageView (including custom tab wrappers). Also migrate the main form to RadForm only if Step 2 allows it; if Form stays KEEP, still complete the RadPageView migration in this batch. Preserve tab names, order, selection and per-tab colors. Update tests that assert on the old tab control type.
 Batch 3: grids and lists, including their context menus. After migration, verify grids use native Telerik theme colors (no SystemColors.Window, no ThemePalette face overlay); keep only pre-existing semantic row colors.
 Batch 4: trees and any remaining complex screens.
After EACH batch run a full build of every affected project and the full test suite. Maximum 3 fix iterations per batch. If a batch is still not green after 3 iterations, restore only the files of that batch to their pre-batch state (from your own copy, not git reset), mark the batch DEFERRED with the reason, and continue. Never leave a screen half-migrated at the end of a batch: it must build, pass its tests and keep its behavior.

BEHAVIOR TO PRESERVE
Everything listed in the Step 1 behavior inventory, verified one by one (do not assume). Also: no clipped text or controls at 100%, 125% and 150% DPI (check layout/anchor/dock/AutoSize properties; note what cannot be verified without running the UI), and no noticeable slowdown loading the largest data set the app handles.

TESTS (mandatory)
- All baseline tests stay green. Edit existing tests only where they reference a migrated control type.
- New tests that must FAIL if the logic is inverted: contrast >= 4.5:1 for every theme; theme selection (dark flag -> dark theme name, light flag -> light theme name); any pure UI rule you touched (for example eligibility of a menu command, filter mapping) still returns the same results as before. Every positive case needs a negative one; a test that passes for any input is wrong.
- If controls can be constructed headlessly in the existing test setup (STA thread), add smoke tests that construct each migrated screen and assert tab count/order (against the Discovery inventory) and menu item names/order. Tab smoke tests are mandatory when the test project already constructs or inspects tabs. If the setup cannot do that, do not build a fragile harness; state it in the report.

VERIFICATION (actually run)
1. Build every affected project (use the .sln or absolute project paths): 0 errors and no new warnings.
2. Run the test suite: report total and failures versus the baseline.
3. Search the source for remaining System.Windows.Forms control instantiations and list each with the reason it was KEPT or DEFERRED.
4. Check git status: confirm no license file, key, credential, secret, Telerik binary or .nupkg was added, and that the only package changes are Telerik references.

DELIVERABLE
1. Discovery Report and the final mapping table with MIGRATE/KEEP/DEFERRED per row.
2. Path of the safety zip.
3. Summary by batch (files created/changed) and the package references added.
4. Build and test output with counts versus the baseline.
5. Remaining WinForms controls and why.
6. Behavior checklist: for each inventory item, verified by test / verified by code reading / NOT verifiable without running the UI.
7. A short manual smoke-test list (concrete clicks) for what could not be verified.
8. Notes: deviations, Telerik theme chosen and why, deployment size impact, licensing observations (no secrets).

CHECKLIST
- [ ] Safety zip created and path printed; baseline recorded
- [ ] Discovery done; no blocker, or stopped with zero code changes
- [ ] No secret, license file, Telerik binary or machine-specific path in the repository
- [ ] Theme bridge in place; runtime theme switch works if the app supports it
- [ ] Contrast >= 4.5:1 tested in every theme
- [ ] Custom-painted controls untouched (charts/canvases only)
- [ ] Tabs/guias migrated to RadPageView (names, order, selection, per-tab styling preserved); not left on TabControl or a custom tab wrapper
- [ ] RadGridView/RadTreeView use native Telerik theme colors (no ThemePalette face overlay, no SystemColors.Window); only pre-existing semantic row colors remain
- [ ] Each batch green before the next; deferred batches restored and reported
- [ ] No change to business logic, data access, services or public APIs
- [ ] Menus, shortcuts, tabs and screens behave as inventoried in Step 1
- [ ] Baseline tests green; new tests added
- [ ] Nothing outside the workspace read or modified
- [ ] No commit, push or deploy
