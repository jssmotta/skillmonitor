FEATURE PROMPT 9 - Skill Monitor: Dark mode rebuilds the form; Info "Re-scan"; purge Missing; About

Run order: 20 (see Prompts/README.md)
Depends on: UI 2 (theme), UI 3 (Info), Features 06–08 as applicable.

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the UI beyond what this prompt describes.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Already executed: UI 2 (ThemeManager), UI 3 (Info tab with "Dark mode" and "Refresh"), Features 06–08, tray "Rescan C:" via MonitoringCoordinator.RescanAsync.
- Database backup: reuse the backup mechanism described in Prompts/02-Features/10-ignored-vendor-roots.md if that prompt was already applied; if it is not present yet, create the same kind of backup here (SQLite online backup API, file next to the database). This prompt must keep working without run 21.
- Problems this prompt fixes:
  1. Toggling Dark mode with in-place ThemeManager.SetTheme leaves native chrome, scroll bars, and some controls half-themed. Decision: dispose and recreate MainForm from scratch under the new theme.
  2. Files removed from disk stay in the inventory as Missing; Info (totals, oldest/newest, pie) and the status-bar item count still treated them as active. Periodic Reconcile must keep Missing rows (so a file can come back as Seen). An explicit full rescan must remove Missing rows that are still gone.
  3. The Info tab has "Refresh" (reload statistics only). Users need a "Re-scan" that re-walks the disk (skills full scan + Downloads reconcile) and then refreshes Info.
  4. The Info tab needs an "About" button (bottom-left) with author / web site / copyright.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: extras (theme rebuild + Re-scan + Missing) ===
InfoControl (Refresh, Dark mode checkbox, how theme is applied today) : FOUND (path)
ThemeManager.SetTheme / Initialize / persistence (Settings "Theme") : FOUND (paths)
MainForm registration in DI (Singleton vs Transient) and SkillMonitorApplicationContext ownership : FOUND (paths)
MonitoringCoordinator.RescanAsync and DownloadsMonitor.ReconcileAsync : FOUND (paths)
How vanished files become Missing (MarkMissing / MarkVanished / ReconcileDownloads) : FOUND (paths)
Info stats SQL filters (Active / ActiveSkill) and CountAll : FOUND (paths)
ISkillRepository (Delete? GetAll includeArchived) : FOUND (path)
Test project : FOUND (path)
===================================
If InfoControl, ThemeManager, or RescanAsync is MISSING, stop and report.


SCOPE

PART A - DARK MODE REBUILDS THE MAIN FORM

A1. When the user toggles "Dark mode" on the Info tab: persist Theme (Light/Dark), call ThemeManager.Initialize (so the new theme is current BEFORE any new control is built), dispose the current MainForm, create a new MainForm from DI, restore bounds / maximized state and the active tab, and show it. Do NOT rely on in-place ThemeManager.SetTheme for this checkbox path.
A2. Shell UI that the form owns (MainForm, SkillTabsControl, InfoControl, TimelineControl, SkillStatusBarControl, and anything else resolved only as part of that tree) must be Transient (or otherwise recreatable). Singletons that outlive the form (tray, inventory, monitors, presenters) stay Singleton.
A3. If the form has unsaved editor changes: ask Yes/No ("Discard them and reload the window for the new theme?"). No → leave the theme and checkbox unchanged. Yes → proceed with dispose/create.
A4. Wire through a small ThemeSwitchService (or equivalent): Info checkbox calls Apply(theme); ApplicationContext supplies the rebuild callback. Without a shell (tests), Apply only persists and Initialize.
A5. After rebuild, the new Info checkbox reflects ThemeManager.IsDark. First paint must already be in the correct theme (no light flash).

PART B - INFO "RE-SCAN" BUTTON

B1. On the Info tab, next to "Refresh", add a "Re-scan" button. Tooltip: "Rescan files on disk and update the inventory (skills and Downloads)".
B2. On click: disable the button while work runs; call the same full skills scan as the tray ("Rescan C:" / MonitoringCoordinator.RescanAsync); then run DownloadsMonitor.ReconcileAsync; then reload Info statistics (same path as Refresh / Activate). Re-enable when finished (and while MonitoringCoordinator.IsScanning).
B3. Failures: log a warning and show a short error on the Info error label; do not crash the UI.
B4. "Refresh" stays statistics-only. Tray rescan behavior is unchanged (skills scan); Downloads cleanup on tray-only rescan follows whatever RunFullScan already does for Skills Missing (Part C).

PART C - MISSING: HIDE FROM ACTIVE VIEWS; PURGE ON FULL RESCAN

C1. Active inventory counts and Info figures exclude Missing the same way they exclude Archived:
    - Info stats (skills count, folders, tokens/bytes where applicable, newest/oldest, pie months): Status NOT IN (Archived, Missing).
    - CountAll (status bar "Items"): exclude Missing.
    - Default lists (Downloads, Items by Folder, and any GetAll(includeArchived: false) path): do not show Missing. With "Show archived" on, Missing may appear together with Archived (same checkbox).
C2. Periodic / scoped Reconcile (skills) still marks vanished files Missing and does NOT delete the row (a restored file can become Seen again).
C3. After a full skills scan (RunFullScanAsync): purge every Skills row with Status = Missing whose file is still absent on disk (hard DELETE; versions/events cascade). After Downloads ReconcileDownloadsAsync: the same purge for Source = Downloads.
    Before the hard DELETE, if there is at least one row to purge, reuse the existing database backup mechanism (the one used by the ignored-roots cleanup in Prompts/02-Features/10-ignored-vendor-roots.md). If none exists yet at that point, create the backup the same way that prompt describes (SQLite online backup API, file next to the database). If the backup fails, do NOT purge and log a warning.
    Backup rules: only when there are rows to purge; at most one backup per full scan; never when the purge has nothing to delete.
C4. ISkillRepository.Delete(long id) (or equivalent) for the purge. Do not leave orphan versions/events.

PART D - INFO "ABOUT" BUTTON

D1. On the Info tab, bottom bar aligned to the left: an "About" button (same style/height as other Info buttons; ThemeManager; DPI).
D2. On click: MessageBox (Information) titled "About Skill Monitor" with exactly this text:
    Author: [Your Name]\r\nWeb site: [your-website.example]\r\nCopyright(c) 2026 - All Rights Reserved.
D3. The author name and the web site live in ONE place only (two public constants, for example AuthorName and AuthorWebsite, on the same class that exposes AboutText), so the maintainer of a fork edits one spot. AboutText is built from those constants. The default values are the placeholders above. Expose AboutText as a public member on InfoControl so tests can assert it without showing a window.
D4. Tooltip: "Author and copyright". Do not open the browser automatically.


RESTRICTIONS

- Do not change scanner discovery rules, Risk, Time-line, Edit/Cancel, or Mark item as seen beyond what is required to wire Re-scan and the theme rebuild.
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`; pure logic/services, no real window):
  1. ThemeSwitchService (or equivalent): Apply with a rebuild callback invokes it; cancel (callback returns false) does not persist a new theme; PersistAndInitialize writes Settings and ThemeManager.Current.
  2. Info / CountAll: a Missing SKILL.md (e.g. CreatedUtc in 1980) does not appear in SkillsCount, Oldest, or the pie; Archived still excluded as today.
  3. Reconcile after File.Delete: Status becomes Missing, GetByPath still finds the row, CountAll does not count it.
  4. Full RunFullScanAsync after File.Delete: GetByPath returns null (row purged); CountAll is 0 for that item.
  5. Downloads reconcile after delete: item is gone from the repository (purged), Strong alerts clear.
  6. A backup is created only when there are rows to purge; a failed backup prevents the purge; a scan with nothing to purge creates no backup.
  7. InfoControl.AboutText contains "Author:", "Web site:", and "Copyright(c) 2026"; it is built from the two constants (change a constant in the test and the text changes); and the default constants are the placeholders "[Your Name]" and "[your-website.example]", NOT a real person's name or site. The test must fail if the constants are ignored.
  Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path) and the full dotnet test output: 0 errors, 0 new warnings, tests green.
4. Notes for the maintainer: confirm Dark mode rebuild, Re-scan on Info, About button, and that Missing no longer pollutes Info/Item counts; wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Dark mode checkbox rebuilds MainForm from scratch (Initialize then dispose/create); unsaved prompt works
- [ ] Shell UI Transient; tray/inventory/monitors remain Singleton
- [ ] Info "Re-scan" next to Refresh; skills full scan + Downloads reconcile + stats reload
- [ ] Info "About" bottom-left with the author / web site / copyright text built from the two placeholder constants
- [ ] Missing excluded from Info, CountAll, and default lists
- [ ] Reconcile keeps Missing rows; full scan / Downloads reconcile purges Missing still gone on disk
- [ ] Purge makes a backup first (only when there is something to purge); a failed backup prevents the purge
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
