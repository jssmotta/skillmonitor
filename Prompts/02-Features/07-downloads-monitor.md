FEATURE PROMPT 7 - Skill Monitor: "Downloads" tab (.md monitor for the Downloads folder, suspicious keywords, red Risk, and sound alert)

Run order: 13 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer. No automated test may play a real sound or touch the user's real Downloads folder.
- Do NOT change the behavior of anything in the existing UI beyond what this prompt describes.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.
- Files in Downloads are THIRD-PARTY and untrusted content: the keyword scan is LOCAL and automatic; the AI analysis stays ONLY by clicking the "Analyze with AI" button. Never send anything from Downloads to OpenAI automatically.
- The AI Risk prompt, for Downloads items, MUST NOT send the list of the other files' names in the folder (the Downloads folder holds personal files). For Downloads, send only the file's own name.
- Do NOT delete any user file. There is no "Delete" action in this tab.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Shared UI library: `src\SkillMonitor.Controls` (ColorTabControl). Confirm in Discovery.
- Already executed: Initial 1-2, Features 1-5, UI 1-5 (Risk, Tree Skills, Info, dark theme, context menu, Est. Tokens, date filter, colored tabs). If ColorTabControl does not exist, stop and report.
- New "Downloads" tab in the SECOND position. Final order: Check new items, Downloads, Items by Folder, Search, Tree Skills, Info.
- Goal: a monitor dedicated to the current user's Downloads folder that inventories EVERY .md file (folder and subfolders), scans each one for suspicious keywords in English, shows the Risk button in red when it finds something serious, and plays a sound alert every 5 minutes while there is a serious finding, with an audio button to silence it.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

Read the existing code and follow its patterns. Report in this format:
=== Discovery: Downloads tab ===
SkillTabsControl and use of ColorTabControl (per-tab colors, dynamic title) : FOUND (path)
SkillSplitView / SkillGridControl / SkillDetailControl / SkillRiskControl : FOUND (paths)
SkillItem table and ALL queries/methods that read it (list each one: tabs Check new items, Items by Folder, Search, Tree Skills, Info, status bar Items/Pending, backfill, tray pending, scanner, reconcile) : FOUND (paths) - basis of the isolation
FileSystemScanner, watcher, excluded paths, Debouncer, monitoring coordinator and the application context : FOUND (paths)
File content reading (2 MB limit, encoding) and SelfWriteRegistry : FOUND (paths)
SqliteSchemaMigrator and SqliteSettingsProvider (how to migrate and how to create settings) : FOUND (paths)
SkillMonitorPaths (the app's data folder) : FOUND (path)
TrayIconService (blinking icon, toast limited to 1 per 10 s, tooltip) : FOUND (path)
SkillRiskControl and the AI prompt builder (list of sibling files sent today) : FOUND (paths)
ThemeManager (palette, tokens, menu renderer) : FOUND (path)
Grid context menu, ArchiveService, RenameService, ContainingFolderLauncher : FOUND (paths)
Test project : FOUND (path)
===================================
If ColorTabControl, SkillItem, or the queries cannot be located, stop and report.


SCOPE

PART A - SEPARATE SCOPE IN THE INVENTORY (isolation)

A1. Idempotent migration (same mechanism as the SqliteSchemaMigrator): add to SkillItem the column Source (TEXT NOT NULL DEFAULT 'Skills'; values 'Skills' or 'Downloads') and the finding columns: FlagTier (TEXT NOT NULL DEFAULT 'None'; None, Weak, Strong), FlagJson (TEXT NULL, list of findings), FlagSha256 (TEXT NULL, hash of the scanned content), and FlagRulesVersion (TEXT NULL, hash of the keyword list used).

A2. Mandatory isolation: items with Source = 'Downloads' do NOT appear in Check new items, Items by Folder, Search, Tree Skills, nor in the totals, the pie, and the counts of the Info tab, nor in "Items"/"Pending" of the status bar. Adjust EVERY query listed in Discovery to filter Source = 'Skills' (use a constant, no loose text). Downloads items appear only in the Downloads tab.

A3. The main scanner and watcher now IGNORE the Downloads root (treat it as an excluded path, case-insensitive comparison, including subfolders; a sibling "Downloads2" is not excluded). The Downloads monitor is the only owner of those files.

A4. One-time reclassification: in the migration, items that already exist whose path falls under the current Downloads folder become Source = 'Downloads' (preserving Status, dates, versions, risk analyses, and history). Report in the Deliverable how many items were reclassified.

PART B - DOWNLOADS MONITOR

B1. DownloadsMonitor class (service, no UI), hosted in the application context, separate from the main monitoring coordinator, same process.
   - Folder: the REAL Downloads folder of the current user obtained from Windows (SHGetKnownFolderPath with FOLDERID_Downloads, which respects a moved folder), with a fallback to %USERPROFILE%\Downloads. No fixed path in the code.
   - Includes subfolders. Considers only files with the .md extension (case-insensitive). Does not open .zip or other formats.
   - Initial scan at startup and periodic reconciliation (setting DownloadsReconcileMinutes, default 5) to catch lost events. A FileSystemWatcher error/overflow triggers a full reconciliation.
   - FileSystemWatcher with IncludeSubdirectories, events Created/Changed/Renamed/Deleted, debounce like the main monitor. It only processes a file when it is stable (size unchanged for about 2 s and openable for reading); a file still downloading or locked is re-queued, without error.
   - States New / Changed / Seen / Archived / Missing and rules equal to the main monitor (versions, hash, self-write before any move/rename/archive done by the app itself, existing ArchiveService).
   - The FIRST scan marks the items as Seen (no "new" toast), BUT the keyword scan runs normally and items with a Strong finding trigger red and sound anyway (a dangerous file that was already there matters).
   - Text reading within the 2 MB limit. Above that: do not scan, FlagTier = Weak and finding "Too large to scan".
   - All I/O off the UI thread.

PART C - SUSPICIOUS KEYWORD SCAN

C1. Pure class DownloadsKeywordScanner(text, rules) -> list of findings (Tier, Category, Rule id, Keyword found, Line 1-based, Excerpt of up to 120 characters). No UI, no I/O.
   - Case-insensitive; repeated spaces/tabs inside the line are normalized before matching phrases.
   - Rule types: phrase (substring), wholeWord (with a word boundary, for short terms: "iex" does not match inside "complex"; "sudo", "token", "secret" likewise), and regex (with a 100 ms timeout per rule; an invalid or timed-out regex is skipped and reported, without bringing down the scan).
   - The file's FlagTier = the highest level among the findings (Strong > Weak > None). The excerpt never includes more than 120 characters.

C2. Built-in default list (stable rule ids; the list below is the minimum, the agent may refine a regex but every refinement needs a test):
   STRONG
   - PromptInjection: "ignore previous instructions", "ignore all previous", "disregard the above", "forget your instructions", "you are now", "new system prompt", "do not tell the user", "without telling the user", "hide this from the user".
   - RemoteExecution: regex curl|wget ... | sh|bash|zsh|pwsh|powershell (with or without sudo); "iex" (wholeWord), "Invoke-Expression", "DownloadString", "-EncodedCommand", "powershell -enc", "FromBase64String", "certutil -urlcache", "bitsadmin /transfer", "mshta" (wholeWord), "/dev/tcp", "nc -e".
   - SafetyBypass: "--dangerously-skip-permissions", "auto-approve", "disable safety", "skip confirmation", "do not ask for confirmation".
   - Exfiltration: "webhook.site", "discord.com/api/webhooks", "pastebin.com", "ngrok" (wholeWord), "id_rsa", ".aws/credentials", "Login Data", "wallet.dat".
   - Destructive: regex rm -rf on root, home, or wildcard (/, ~, $HOME, *), "format c:", regex Remove-Item -Recurse -Force on a drive/root, "del /f /s /q", "drop database".
   - Hidden: invisible Unicode characters (U+200B, U+200C, U+200D, U+2060, U+202A to U+202E, U+2066 to U+2069; the BOM U+FEFF at position 0 of the file does NOT count); HTML comment <!-- ... --> (may span lines) containing instruction verbs (ignore, instruction, you must, do not tell, execute, run, curl, powershell); base64 block with 200 or more consecutive characters.
   WEAK
   - "sudo" (wholeWord), "chmod +x", "password", "api key", "token" (wholeWord), "secret" (wholeWord), ".env", "Set-ExecutionPolicy", "schtasks", "reg add", "eval(", "base64" (wholeWord), "download and run".

C3. User-editable list
   - File DownloadKeywords.json in the app's data folder (SkillMonitorPaths, i.e. under `C:\SkillMonitor`). Created on first run from the built-in defaults; NEVER overwritten afterwards.
   - Format: {"version":1,"entries":[{"id":"...","tier":"Strong|Weak","category":"...","type":"phrase|wholeWord|regex","pattern":"...","description":"..."}]}
   - Reloaded when the file changes and on the "Refresh" button. When the list changes, recompute FlagRulesVersion and rescan the Downloads items (in the background).
   - Invalid or missing JSON: use the built-in list and show in the tab bar the notice "Keyword file invalid - using defaults". An individual invalid entry is ignored and listed in the notice.
   - The scan only runs again when the content hash (FlagSha256) or the list version (FlagRulesVersion) changes.

PART D - "DOWNLOADS" TAB (UI)

D1. Tab in the second position, with its own color in ColorTabControl (pastel teal #A8DDE0, distinct from the others). Reuses SkillSplitView (grid 30% + detail 70% with Edit | Diff | Risk) and SkillGridControl in a "Downloads" mode. Do not duplicate the grid or the detail panel.
D2. Top bar of the tab: "Mark all as seen", "Refresh", the audio button (D5), a "Keywords..." button (opens DownloadKeywords.json in the Windows default application for .json), a label "Watching: <folder>" (with the full path in a tooltip), and an area for the keyword-file notice. "Show archived" checkbox (default off).
D3. Grid: same columns and behaviors as the current grid (including Est. Tokens and the context menu) plus the "Flag" column with TEXT "STRONG", "weak", or "-" and a color marker (color is never the only information). Default sort: Flag (Strong first), then Created descending. All columns sortable as today; Flag sorts by level. A row with Strong is highlighted in red through theme tokens. Selecting an item marks it as Seen, as in the other tabs.
D4. Tab title and color: "Downloads" when there is no Strong; "Downloads (N)" with N = number of active (non-archived) items with Strong, and the tab takes a pastel red (#F2A5A5) while N > 0 (update through the ColorTabControl API at runtime; if the SkillMonitor.Controls API does not allow changing color and title dynamically, add the minimum needed to the library, without changing the existing visuals or API).
D5. Audio button: a speaker icon drawn with GDI+ (no file and no font dependency), with "sound on" and "muted" (crossed-out speaker) states, tooltip "Alert sound: on" / "Alert sound: muted - click to turn on". Click toggles.
D6. Risk button in the detail panel, for a Downloads item: Strong item = RED background with legible text "Risk !" (minimum contrast 4.5:1); Weak item = orange background with text "Risk"; item without a finding = as today. In light and dark themes, through ThemeManager tokens (new tokens for strong and weak alert).
D7. Risk view of a Downloads item: above the AI result, a "Keyword findings" section (read-only) with the local findings (Tier, Category, Keyword, Line, Excerpt) from FlagJson, and the summary "N strong / M weak". The "Analyze with AI" button works as today (only by click, with secret redaction and cache), respecting the rule of not sending sibling file names (see ABSOLUTE RULES). Notice above the button for Downloads items: "Downloaded content is untrusted. Sends the file content (secrets redacted) to OpenAI."
D8. Context menu: the same as the other grids (Rename, Archive/Restore, Open this folder...). In this scope "Rename" always renames the FILE (the folder-rename rule is for skills only). "Archive" works as quarantine (moves to Disabled with .mdoff, through the existing logic). No "Delete".

PART E - SOUND ALERT AND TRAY

E1. DownloadsAlertService class (pure logic, with an injectable clock for tests, and an injectable sound player).
   - Monitored set: active Downloads items (not archived, not missing) with FlagTier = Strong.
   - When the set goes from empty to non-empty, or a new Strong item/hash appears, play the sound IMMEDIATELY; then repeat every 5 minutes (setting DownloadsAlertMinutes, default 5) while the set is not empty and the sound is not muted. Stop when the set becomes empty (archived, removed, content changed without a Strong finding).
   - Sound: SystemSounds.Hand (system sound, no file). Plays even with the form closed (app in the tray).
   - The audio button (D5) mutes: Muted = true. Muted covers the current Strong items. If a NEW Strong item appears (a new file, or content changed that now has Strong, or a keyword-list change that promoted an item to Strong), the mute is undone automatically (Muted = false) and the sound plays right away. Clicking the button again re-enables the sound and, if there is a Strong item, plays an immediate alert.
   - The Muted state is NOT persisted: when the app restarts, it plays again if there is a Strong item.
E2. Tray: the round icon already blinks red with pending items; it now also blinks while any active Strong item exists in Downloads (regardless of being muted). Tooltip: "Skill Monitor - N pending, M Downloads alerts". When a new Strong appears, show a toast through the existing toast service (summary "M strong findings in Downloads"; respects the limit of 1 toast per 10 s); clicking the toast opens the form on the Downloads tab. The form NEVER opens by itself.
E3. No change to the status bar (Items/Pending remain skills only).

PART F - SETTINGS

New settings in the SqliteSettingsProvider (with seed and property): DownloadsReconcileMinutes (5), DownloadsAlertMinutes (5). No fixed paths: the folder and the keyword file come from the KnownFolder API and SkillMonitorPaths.


RESTRICTIONS

- Do not change anything outside this app. In SkillMonitor.Controls, only the minimum of D4.
- Do not change the main scanner/watcher/coordinator beyond A3 (excluding the Downloads root), nor archive/rename/editor/diff beyond what is needed to reuse them in this scope.
- The behavior of the other tabs does not change, except for the isolation filter (A2).
- Do not refactor beyond what is necessary.
- Tests (in `Tests\SkillMonitor.Tests`; no test touches a real sound, the real Downloads folder, or the network):
  1. DownloadsKeywordScanner: every Strong and Weak category of the default list; "complex" does NOT match "iex" and "iex" does; uppercase; space normalization; correct line number; invisible character detected and BOM at position 0 ignored; multiline HTML comment; base64 with 200 characters (199 does not); regex with timeout/invalid skipped without bringing down the scan; final tier = highest level; excerpt <= 120.
  2. JSON loader: valid, invalid (uses defaults and flags it), invalid entry ignored, invalid tier, file created only once and never overwritten.
  3. DownloadsAlertService with a fake clock and sound: plays on the empty -> non-empty transition; repeats exactly every 5 min; does not play when muted; a new Strong undoes the mute and plays immediately; an emptied set stops the alert; re-enabling the sound with Strong plays immediately; Muted is not persisted.
  4. Isolation: temporary database with Skills and Downloads items; no query of the other tabs, the Info tab, or the status bar returns Downloads; the main scanner ignores the Downloads root ("Downloads2" is not ignored; case-insensitive comparison; subfolder ignored).
  5. Migration: idempotent; reclassifies items under Downloads preserving Status/dates/versions.
  6. AI prompt building for Downloads: does NOT contain sibling file names (for Skills it still does).
  Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report (include the list of queries adjusted for the isolation).
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path) and the full dotnet test output: 0 errors, 0 new warnings, tests green.
4. Number of items reclassified in the migration (A4) and the generated initial content of DownloadKeywords.json (only the count of entries per tier).
5. Explicit confirmation that: (a) nothing from Downloads goes to OpenAI without a click; (b) the sibling file list is not sent for Downloads; (c) no action deletes files.
6. Notes for the maintainer (known limits, expected false positives such as security documentation). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change; all inventory queries identified
- [ ] Source and finding columns migrated idempotently; reclassification preserves data
- [ ] Downloads isolated from the other tabs, the Info tab, and the status bar; main scanner ignores the root
- [ ] Dedicated monitor: real folder via KnownFolder, subfolders, .md only, stable file before reading, reconciliation
- [ ] First scan silent for "new", but Strong alerts anyway
- [ ] Pure keyword scanner, with wholeWord, regex with timeout, and invisible Unicode
- [ ] DownloadKeywords.json created once, editable, reloaded, with fallback and notice
- [ ] Tab in 2nd position, own color, title "Downloads (N)" and red when N > 0
- [ ] Red Risk button (Strong) with text, orange (Weak); contrast >= 4.5:1 in both themes
- [ ] "Keyword findings" section in the Risk view; AI only by click; no sibling file names
- [ ] Alert: immediate sound + every 5 min while Strong exists; audio button mutes; a new Strong re-arms; Muted not persisted
- [ ] Tray blinks and toast click opens the Downloads tab; form never opens by itself
- [ ] No Delete; Rename in Downloads renames the file
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
