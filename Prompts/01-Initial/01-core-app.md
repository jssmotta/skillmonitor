INITIAL PROMPT 1 - Skill Monitor: core application

Run order: 1 (see Prompts/README.md)

GOAL

Create a new Windows application called Skill Monitor (display name: SKILL MONITOR). It is a WinForms, tray-resident app that continuously monitors the creation and modification of:
  (a) any file inside folders named ".skills" (recursive), and
  (b) any file named SKILL.md, in any folder of the C:\ drive (even outside .skills).
It keeps an inventory in SQLite and opens a UI to review, compare (diff), edit, search, and archive those items.


ABSOLUTE RULES

- Do NOT deploy, publish, install, register a scheduled task or a service. Only build (dotnet build -c Release) and run the tests.
- Do NOT run SkillMonitor.exe during this task. Visual validation belongs to the maintainer.
- Do NOT commit and do NOT push. At the end, present the summary and `git status` for the maintainer to decide.
- No secrets, tokens, or passwords in code, logs, or the final report.
- If the .NET 11 SDK is not installed, do NOT downgrade: keep net11.0-windows and say in the final summary that the build could not be verified.
- No network access at runtime.
- Do NOT add NuGet packages other than the ones listed under TECHNOLOGY.


REPOSITORY LAYOUT

- Create the application under `src\SkillMonitor` (project file: `src\SkillMonitor\SkillMonitor.csproj`).
- Create the test project under `Tests\SkillMonitor.Tests` (project file: `Tests\SkillMonitor.Tests\SkillMonitor.Tests.csproj`). All tests of the whole repository live in the `Tests` folder.
- Create `SkillMonitor.sln` at the repository root (if it does not exist) and add both projects. Optionally create a root `Directory.Build.props` with the shared properties (Nullable, ImplicitUsings, LangVersion).
- Do not touch `Prompts\`, `.cursor\`, or any other folder.


TECHNOLOGY

- .NET 11 (TargetFramework net11.0-windows), WinForms, C#, nullable enabled, ImplicitUsings. Identifiers and comments in American English.
- SQLite through Microsoft.Data.Sqlite (WAL mode, foreign keys on).
- Line diff: NuGet package DiffPlex behind the IDiffService interface. If the package cannot be restored, implement your own LCS/Myers inside DiffService (same interface).
- Dependency injection with Microsoft.Extensions.DependencyInjection and simple Logging. No other packages besides the ones listed.
- SOLID: small classes with one responsibility, dependencies by interface, no business rules in the UI (simple Presenter or ViewModel), services testable without WinForms.


CODE STRUCTURE (suggested; keep it consistent)

- Core/ : models and interfaces.
  SkillItem model: Id, FullPath (original path), FolderPath, FileName, SkillName, Description, SizeBytes, Sha256, CreatedUtc, ModifiedUtc, FirstSeenUtc, LastSeenUtc, Status, ArchivedPath.
  Status enum: New, Changed, Seen, Archived, Missing.
  SkillVersion model: Id, SkillItemId, Sha256, CapturedUtc, Reason (Discovered, Changed, Saved, Restored), SizeBytes (the content is stored in the database, compressed).
  Diff models: DiffLine (Kind: Unchanged/Added/Removed, OldNumber?, NewNumber?, Text) and DiffResult (lines, counts of added and removed).
  Interfaces: ISkillRepository, ISkillVersionRepository, IInventoryScanner, ISkillWatcherService, IDebouncer, ISelfWriteRegistry, ISkillArchiveService, ISkillSearchService, IFileContentService, IDiffService, INotificationService, IClock, ISettingsProvider.
- Infrastructure/ : SqliteSkillRepository, SqliteSkillVersionRepository, SqliteSchemaMigrator (PRAGMA user_version), FileSystemScanner, SkillWatcherService, Debouncer, SelfWriteRegistry, FrontmatterParser, FileHasher (with retry when the file is locked), ArchivePathBuilder, FileContentService (preserves encoding and line endings), GzipTextCompressor, DiffService, ReparsePointGuard, SkillMonitorPaths.
- Application/ : InventoryService (applies events and reconciliation), VersionCaptureService, ArchiveService, SearchService, DiffViewModelBuilder (collapses unchanged stretches), PendingState (observable pending counter).
- UI/ : MainForm (thin shell), TrayIconService, and separate UserControls (one per responsibility):
  SkillTabsControl, SkillSplitView, SkillGridControl, SkillDetailControl, SkillEditorControl, SkillDiffControl, SearchBarControl, SkillStatusBarControl.


DATA AND FOLDERS (all paths centralized in ONE class: SkillMonitorPaths)

- Base folder: `C:\SkillMonitor` (create it if it does not exist). It can be overridden by the environment variable SKILLMONITOR_HOME. That literal may exist only inside SkillMonitorPaths.
  - `C:\SkillMonitor\inventory.db` (SQLite, WAL)
  - `C:\SkillMonitor\Disabled\` (archived files)
  - `C:\SkillMonitor\logs\` (plain text log, 7-day rotation, never the content of monitored files)
- Everything else the app stores (settings, keyword files, backups) also lives under the base folder.


MONITORING SCOPE

- Monitored item = (a) any file inside a ".skills" folder (target name configurable in Settings, default [".skills"], case-insensitive) OR (b) any file named SKILL.md (case-insensitive) in any folder, even outside .skills. For (b), inventory only SKILL.md itself.
- Only drive C:\. Other drives (D:\, E:\, network, removable) are OUT of scope.
- Initial scan: all of C:\ (includes C:\Users of the current user). Runs in the background at low priority on the first run (Settings InitialScanCompleted missing) and from the tray menu "Rescan C:". Walk directories recursively; in each directory: if its name is a target, inventory all files inside it; and look for SKILL.md with EnumerateFiles("SKILL.md") (one pattern per directory, without enumerating every file).
- Ignore during scan: reparse points / junctions / symlinks (see REPARSE POINT PROTECTION), C:\Windows, C:\$Recycle.Bin, C:\System Volume Information, C:\Recovery, C:\PerfLogs, node_modules and .git folders, and the app's own base folder (includes Disabled\). The exclusion list lives in Settings.
- Handle UnauthorizedAccessException and IOException without aborting the scan. Show progress in the status bar and allow cancelling.
- BASELINE: the result of the FIRST complete scan enters with Status = Seen (silent baseline): no toast, no blinking icon, and with a version snapshot (Reason Discovered). After the baseline, every inventoriable file that appears for the first time enters as New.
- Automatic full rescan of C:\ every 24 hours (Settings, 0 = off), at low priority, to find new SKILL.md files outside the watched roots. Items found after the baseline enter as New.


REPARSE POINT PROTECTION

A junction or symbolic link that points back to an ancestor creates an infinite chain of folders and duplicates the same physical files at ever deeper paths. Prevent it from day one.

- ReparsePointGuard class (pure when possible, with injectable file-attribute access for tests):
  - IsReparsePoint(directoryOrFile): FileAttributes.ReparsePoint.
  - IsUnderReparsePoint(path): any ancestor (up to the drive root) is a ReparsePoint. Cached per directory (invalidatable) so the disk is not queried for every file.
- The scanner does NOT enter directories that are reparse points (junctions, symbolic links, mount points) in the initial scan, the rescan, and the reconciliation. If it uses EnumerationOptions, set AttributesToSkip including ReparsePoint (and keep the current exclusions). Log (informational, once per path) every skipped link, without generating an inventory event.
- Files that are themselves symbolic links to files are not inventoried (skip and log).
- InventoryService.ProcessPathsAsync (entry point for the watcher and the debouncer) discards paths that pass through a ReparsePoint before any write.
- Extra defense against absurd paths: if a path is longer than 240 characters AND repeats the same sequence of 2 segments 3 or more times, discard it and log it. This must not affect normal long paths.


WATCHERS (FileSystemWatcher)

Goal: little noise and no need to watch all of C:\ by LastWrite.

1) Root watchers, to discover new items:
   a) `C:\Users`
   b) every folder listed in the Settings key ExtraWatchRoots (semicolon-separated absolute folders on C:\; default empty; non-existent folders are ignored)
   All with IncludeSubdirectories=true, Filters = ["SKILL.md", ".skills"] (the configured target names), NotifyFilter only FileName | DirectoryName (create, rename, delete) and InternalBufferSize of 64 KB. Drop everything else without logging and ignore excluded paths. When a new SKILL.md or a new .skills folder is detected: inventory it and create the corresponding modification watcher.
2) Modification watchers (one per monitored folder):
   - Per known .skills folder: IncludeSubdirectories=true, NotifyFilter FileName | DirectoryName | LastWrite | Size | CreationTime.
   - Per parent folder of a SKILL.md outside .skills: IncludeSubdirectories=false, Filter "SKILL.md", NotifyFilter FileName | LastWrite | Size. Do not create it if that folder is already inside a watched .skills folder.
   Create when discovered and remove when the folder no longer exists.
3) The Error event of any watcher (buffer overflow): schedule a reconciliation of the affected root or folder, at most once every 5 minutes per target.
4) Debounce: 2-second window per path (trailing), processing in batches. This also removes duplicate events between the root watcher and the modification watcher. Before reading or hashing, wait for the file to unlock (short retry, about 10 seconds maximum).
5) Do not react to the app's own writes: the SelfWriteRegistry records path and timestamp when the app saves, archives, or restores. Matching events within 5 seconds do NOT generate New/Changed or a toast, but the inventory is updated silently (hash, size, modified date).
6) Reconciliation (compares disk x SQLite for all known items and known .skills folders): at startup (detects changes made while the app was closed), every 30 minutes (Settings), and after a watcher Error. A file that disappeared becomes Status Missing (do not delete the row).


SQLITE INVENTORY

- SkillItem table with the model fields. Unique index on FullPath (NOCASE), and indexes on FolderPath, Status, and CreatedUtc.
- SkillVersion table (Id, SkillItemId FK, Sha256, CapturedUtc, Reason, SizeBytes, ContentGz BLOB). Index on (SkillItemId, CapturedUtc DESC).
- Events table (Id, SkillItemId, TimestampUtc, Kind [Created, Changed, Deleted, Renamed, Archived, Restored, Seen], Detail).
- Settings table (Key, Value) with the defaults above.
- Schema versioned by PRAGMA user_version, with a simple migrator. Migrations are idempotent.
- Status rules:
  - New file (after the baseline) = New.
  - Hash different from the last known hash = Changed.
  - The user selected or marked it = Seen.
  - Archived = Archived.
  - Disappeared from disk = Missing.
- SkillName and Description: read the YAML frontmatter (name, description) of SKILL.md. If there is none, use the parent folder name as SkillName.
- Dates: store the file's CreationTimeUtc and LastWriteTimeUtc, and the monitor's FirstSeenUtc. The UI shows local time in the format dd/MM/yyyy HH:mm:ss.
- SHA-256 hash of the content.


VERSIONS AND DIFF

Version capture (VersionCaptureService):
- Text files only: size up to 2 MB and no NUL byte in the first 8 KB. The others have no version and no diff.
- Store the decoded text (detected encoding) as UTF-8 compressed with GZip in the ContentGz field.
- Insert a version only if the hash differs from that of the item's last version. Capture points: discovery/baseline (Discovered), detected change (Changed), save from the editor (Saved), and restore from archive when the hash differs (Restored).
- Retention: keep the last 20 versions per item (Settings DiffMaxVersionsPerFile), deleting the oldest after each insert.

Computation (IDiffService / DiffService):
- Line diff between two texts. Normalize line endings (CRLF x LF) before comparing. "Ignore whitespace" option (default off).
- Returns DiffResult with Unchanged/Added/Removed lines, old/new numbering, and totals.
- DiffViewModelBuilder collapses long unchanged stretches (more than 6 consecutive lines): shows 3 context lines on each side and one line "... N unchanged lines ..."; a "Show all" checkbox expands everything.

Default comparison:
- Left = chosen version; right = current state (file on disk, or the editor text if there are unsaved changes, labeled "Current (unsaved)").
- Default left version: the version immediately before the current one. An item with a single version (new file): compare with empty, showing everything as added.


TRAY AND NOTICES

- NotifyIcon with a ROUND icon drawn at runtime through GDI+ (no .ico file).
  - Pending = 0 (New + Changed): gray or green circle, fixed.
  - Pending > 0: BLINKING RED circle (alternates red / dark red every ~500 ms). It starts blinking when a new or changed file is detected (after the baseline) and stops when pending returns to 0.
  - Tooltip: "Skill Monitor - N pending".
- Toast: when a batch finishes (after the debounce) with New or Changed items, show a toast through NotifyIcon.ShowBalloonTip with a summary ("N new / M changed"). CLICKING the toast (BalloonTipClicked) opens the form on the "Check new items" tab. Group notices: at most 1 toast every 10 seconds.
- The form NEVER opens by itself. It only opens by clicking the toast, clicking or double-clicking the icon, or the "Open" menu item.
- Tray menu: Open, Rescan C:, Mark all as seen, "Start with Windows" (checkbox, writes HKCU\Software\Microsoft\Windows\CurrentVersion\Run, default OFF), Exit.
- Single instance (named Mutex). A second instance signals the first (EventWaitHandle) to open the form and exits.
- Closing the form (X) only hides it. "Exit" really quits.


MAIN FORM (one UserControl per responsibility)

- MainForm: thin shell hosting SkillTabsControl (Dock Fill) and SkillStatusBarControl (Dock Bottom).
- SkillTabsControl: 3 tabs with these exact titles: "Check new items", "Items by Folder", "Search". Each tab hosts a SkillSplitView.
- SkillSplitView: grid on the LEFT taking 30% of the width and SkillDetailControl on the RIGHT (70%). Keep the 30/70 ratio when resizing the form; the user can drag the splitter.
- SkillGridControl (reusable, parameterized by mode): columns Archive (icon), Skill, File, Folder, Created, Modified, Size, Status.
  - Since the area is narrow (30%), use horizontal scrolling; Skill, File, and Created are visible by default.
  - Sortable by clicking any header, especially Created and Modified (sort by the DateTime value, not by the text). Default sort: Created descending.
  - Pending items (New/Changed) in bold. Single selection.
  - Selecting an item loads the file in the detail panel and the status bar shows the details.
  - Icon column: archive (only for active .md files). On Archived items, show a restore icon.
- "Check new items" tab: New and Changed items. Selecting an item marks it as Seen (the bold goes away), but the row stays until "Refresh". Bar with "Mark all as seen" and "Refresh" buttons.
- "Items by Folder" tab: all active items, default sort by Folder then File. "Show archived" checkbox (default off).
- "Search" tab: SearchBarControl with incremental filter (300 ms debounce) by skill name, file name, and folder name/path (contains, case- and accent-insensitive). "Include archived" checkbox.
- SkillDetailControl: hosts SkillEditorControl and SkillDiffControl, with a toggle bar "Edit | Diff". Default opening: a Changed item opens in Diff; the others open in Edit. The user's choice holds until they switch.
- SkillEditorControl:
  - Multiline TextBox with a monospaced font (Consolas).
  - Ctrl+S saves; "*" indicator when modified; Save, Reload, and "Open containing folder" buttons.
  - If the file changes on disk while open, show a notice with "Reload" / "Keep mine".
  - Preserve encoding (detect BOM; default UTF-8 without BOM) and the original line ending.
  - Open as text only up to 2 MB. Binary or larger: message and an "Open with default app" button.
  - On save: register self-write, capture a version (Saved), and update the inventory.
  - When switching items with modified text, ask whether to discard.
- SkillDiffControl:
  - Top bar: "Compare with" ComboBox listing the versions (local date/time, reason, first 8 characters of the hash), right-side label ("Current" or "Current (unsaved)"), totals "+N / -M", "Prev change" and "Next change" buttons, "Ignore whitespace" checkbox, "Show all" checkbox.
  - Body: unified (inline) diff in a read-only RichTextBox with a monospaced font: added line with light green background and "+" prefix, removed line with light red background and "-" prefix, unchanged line without color; each line shows the old and new numbers before the text.
  - "Load selected version into editor" button: puts the chosen version's text into the editor as an UNSAVED change (never overwrites the file directly); the user decides whether to save.
  - Items without versions, or binaries: show the message "No text versions available".
- SkillStatusBarControl (StatusStrip), for the selected item: Created (dd/MM/yyyy HH:mm:ss), Modified (dd/MM/yyyy HH:mm:ss), Size (KB/MB), Status, Original path (full, with tooltip, click copies) and the first 8 characters of the SHA-256. On the right: total items, total pending, and scan progress.


ARCHIVE AND RESTORE

- Archive (.md only, including SKILL.md outside .skills): move the file to the base folder's Disabled\ folder reproducing the original path WITHOUT the drive letter, with the extension changed from .md to .mdoff.
  Example: `C:\Users\x\.skills\a\SKILL.md` => `C:\SkillMonitor\Disabled\C\Users\x\.skills\a\SKILL.mdoff`
- Create the necessary folders. If the destination already exists, append the suffix yyyyMMddHHmmss before .mdoff.
- Store ArchivedPath, Status=Archived, and an Archived event. Register in the SelfWriteRegistry to ignore the generated events. Ask for confirmation (Yes/No) before archiving. If the editor holds the file with unsaved changes, ask first. The item's versions (snapshots) remain.
- Restore: move back to the original FullPath (.mdoff => .md), recreating folders if missing. If a file already exists at the destination, do NOT overwrite: warn the user. Status returns to Seen and a Restored event is stored.
- The Disabled\ folder is not monitored (it is excluded and uses the .mdoff extension).
- Never leave an inconsistent state: if the move fails, do not update the database; if the database fails after the move, try to undo the move.


QUALITY

- CancellationToken in long operations. No .Result or .Wait on the UI thread; return to the UI through SynchronizationContext.
- HighDpi (PerMonitorV2) configured the standard .NET 11 way.
- Correct Dispose of watchers, timers, NotifyIcon, and mutex.
- UI text in English (tab names exactly as above). Dates and times in local time.
- Never write the content of monitored files to the log.
- No dead code and no over-engineering. Do NOT implement in this delivery: security heuristics, Zone.Identifier, FTS5, CLI, metrics, side-by-side view with synchronized scroll.


TESTS (Tests\SkillMonitor.Tests, xUnit, no WinForms instantiated)

- Debouncer: groups a burst of events for the same path.
- SelfWriteRegistry: ignores within the window and expires afterwards.
- ArchivePathBuilder: C:\ becomes Disabled\C\..., .mdoff extension, collision handling.
- FrontmatterParser: with and without frontmatter.
- Scanner exclusion and target rules (using temporary folders): finds files in .skills and SKILL.md outside .skills; ignores node_modules, .git, and the base folder.
- Baseline: the first scan stores Seen; a new file after the baseline stores New.
- SqliteSkillRepository (temporary file): upsert, status transitions, and ordering by CreatedUtc.
- SqliteSkillVersionRepository: inserts only when the hash changes, 20-version retention, GZip compression round trip.
- DiffService: added, removed, and modified line; CRLF x LF normalization; ignore whitespace; counts.
- DiffViewModelBuilder: collapse of long unchanged stretches, with 3 context lines.
- ReparsePointGuard with a fake attribute source: normal file, ReparsePoint directory, ReparsePoint ancestor at any level, cache and invalidation.
- Scanner with a temporary tree containing a directory that links back to an ancestor (create the junction in the test, for example with "cmd /c mklink /J"; if the environment does not allow creating the link, use the fake attribute source instead of silently skipping, and record the reason): the scan finishes, does not enter the link, does not duplicate items, and produces no paths with repeated segments.
- ProcessPathsAsync: a path passing through a ReparsePoint is discarded without writing.
- Repetitive-path heuristic: a long path repeating 2 segments 3 times is discarded; a legitimate long path without repetition is not.
- Each test must fail if the logic is inverted.


DELIVERABLE

- `dotnet build -c Release` and `dotnet test` with no errors and no new warnings.
- Final checklist in the summary: [ ] everything inside src\SkillMonitor and Tests\SkillMonitor.Tests; [ ] no deploy/publish/commit; [ ] paths only in SkillMonitorPaths; [ ] D:\ and E:\ out of scope; [ ] silent baseline; [ ] SKILL.md outside .skills detected; [ ] diff working with versions; [ ] reparse points never followed; [ ] tests green.
- Short final summary: tree of created files, decisions made, any divergence from this prompt, and items not done. Visual validation of the UI is left to the maintainer.
