FEATURE PROMPT 10 - Skill Monitor: ignored roots (vendor installations) with inventory cleanup

Run order: 21 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Only build and tests.
- Do NOT change anything in the UI beyond what this prompt asks. This prompt asks for NO visual change.
- Do NOT install new NuGet packages.
- Do NOT delete or move any file on disk. Only the SQLite inventory is affected.
- If MSB3026 / MSB3027 (locked file) appears, only report it. Do NOT kill processes.
- Comments and identifiers in American English; user-facing messages and log text in American English.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Already executed: Initial 1-2 and Features 1-8 (at least Initial 1; the Downloads prompts are optional, see Discovery).

Problem: vendor installations under Program Files generate permanent noise in the "Check new items" tab. Real example:
`C:\Program Files\Microsoft VS Code Insiders\0d15d4d602\resources\app\extensions\copilot\assets\prompts\skills\...`
VS Code Insiders creates a new folder (the commit hash) on every update, so every version produces dozens of "New" items again. The executable has a valid Authenticode signature from Microsoft; the folder only accepts writes from an administrator.

Goal: a configurable list of IGNORED ROOTS that the scanner, the watcher, and the reconciliation do not inventory, plus a cleanup of what was already inventoried inside those roots.

Security decision already taken (do not change): only roots under Program Files are defaults. Do NOT include `AppData\Roaming\Code*\agentPlugins` or any user-writable folder as a default; the correct treatment for those is different (duplicates by hash, a future prompt).

- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: ignored roots ===
SkillMonitor.csproj and the test project (absolute paths) : FOUND | MISSING
How the scanner, the FileSystemWatcher, and the reconciliation exclude folders today (excluded folder names, the exclusion of the app base folder, the reparse-point skip, and the Downloads-root exclusion if it exists): file and method of each : FOUND (paths)
Where editable configuration files live (for example DownloadKeywords.json, if Features 7 was applied) and how they are loaded and recreated with default values : FOUND (path) | DOES NOT EXIST (then follow the SkillMonitorPaths pattern: file under `C:\SkillMonitor`)
Existing database backup mechanism (a one-time cleanup or migration that backs up inventory.db) : FOUND (path) | DOES NOT EXIST (then create one, see item 6)
The canonical path normalization already used for path comparison : FOUND (path)
Where the Downloads tab isolates items (SkillItem.Source = 'Downloads'), if it exists. This change MUST NOT affect the Downloads tab : FOUND | NOT PRESENT
Which of these tables exist: SkillItem, SkillVersion, Events, RiskAnalyses, NotificationQueue : FOUND (list)
Test project : FOUND (path)
===================================
If a mandatory item is MISSING (project, scanner, watcher, or reconciliation), stop and report before changing anything.


SCOPE

1. Configuration file IgnoredRoots.json, stored in the same location and following the same pattern as the other editable configuration files (under `C:\SkillMonitor`, through SkillMonitorPaths). Format: a list of absolute folder paths. Created with these defaults if it does not exist (build them from the Windows known folders ProgramFiles and ProgramFilesX86, not from literals):
   - <ProgramFiles>\Microsoft VS Code
   - <ProgramFiles>\Microsoft VS Code Insiders
   - <ProgramFilesX86>\Microsoft VS Code
   - <ProgramFilesX86>\Microsoft VS Code Insiders
   If the file is invalid (broken JSON), log a warning, use the defaults in memory, and do NOT overwrite the user's file. Once created, the file is never overwritten.

2. A single matcher (one class, reused by the scanner, the watcher, and the reconciliation):
   - case-insensitive comparison, over the canonical path (the same normalization the app already uses for path comparison);
   - match by PREFIX WITH A FOLDER BOUNDARY: `C:\Program Files\Microsoft VS Code` does NOT match `C:\Program Files\Microsoft VS Code Insiders\...` (the character after the prefix must be \ or the end of the path);
   - accept a trailing slash and doubled backslashes in the configuration;
   - no wildcards, no regex.

3. Apply the matcher in the scanner, in the watcher (ignore the event), and in the reconciliation. An ignored folder must not even be walked (pruning), so no time is spent on it.

4. Safety guard: when loading the list, if a root is inside any user profile (C:\Users\...) or inside the Downloads folder, LOG a warning ("user-writable root: blind spot risk") and still respect the user's configuration. Do not block. Derive the user-profile location from the Windows known folders, not from literals.

5. Idempotent cleanup at startup: remove from SQLite the items already inventoried whose path matches any ignored root (SkillItem and the dependent tables that exist: SkillVersion, Events, RiskAnalyses/cache entries of those items, pending NotificationQueue entries of those items), in ONE transaction.
   - Only create a database backup (see item 6) if there are rows to remove;
   - log how many items were removed per root;
   - a second run with no new roots = no change and no new backup;
   - do NOT touch items with Source = 'Downloads' (if that scope exists).
   Run it in the background, before the first reconciliation, without generating New/Changed events and without a toast. When it finishes with removals, raise the existing inventory-change event so the tabs reload.

6. Backup: reuse the existing backup mechanism. If none exists, create a small DatabaseBackupService that uses the SQLite online backup API (SqliteConnection.BackupDatabase) to write `inventory.db.bak-<yyyyMMddHHmmss>` next to the database, consistently (including the WAL content). If the backup fails, do NOT run the cleanup.

7. No visual change. The counters (Items, Pending) reflect the cleanup naturally.


RESTRICTIONS

- No behavior change beyond what is described.
- Do not ignore agentPlugins, `.codex`, or any user-writable folder by default.
- Do not validate the Authenticode signature (out of scope; avoid complexity).
- Do not create a settings screen; the file is edited by hand.
- Do not refactor beyond what is necessary. No hard-coded paths.


MANDATORY TESTS (in `Tests\SkillMonitor.Tests`; each must FAIL if the logic is inverted)

- Matcher: matches a path inside the root; does NOT match "Microsoft VS Code Insiders" when only "Microsoft VS Code" is in the list (folder boundary); case-insensitive; trailing slash; doubled backslashes; a path equal to the root itself.
- Scanner: a .md file inside an ignored root is NOT inventoried; the same file outside the root is inventoried; the ignored folder is not walked (verify with a fake or counting enumerator).
- Watcher/reconciliation: an event inside an ignored root does not generate an item.
- Cleanup: removes ONLY items under the roots (and their dependents), preserves the others, and preserves Source = 'Downloads'; transactional (a failure rolls everything back); idempotent; a backup is created only when there is something to remove; a failed backup prevents the cleanup.
- Invalid JSON: uses the defaults in memory and does not overwrite the file; a valid file is never overwritten.
- Safety guard: a root under the user profile or Downloads logs the warning and is still respected.
- Add a negative case for each positive case; a test must not pass with any input.


DELIVERABLE

1. Discovery report (FOUND/MISSING with paths).
2. List of created and changed files and a summarized diff.
3. Clean build, with the absolute path of the csproj used: 0 errors, no new warnings.
4. Test results (dotnet test on the test project) with counts.
5. Notes for the maintainer (risks, decisions, questions). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] No file on disk deleted or moved
- [ ] Downloads tab unchanged (if present)
- [ ] No visual change
- [ ] Build 0 errors and tests green (or a failure with a known reason, reported)
- [ ] No new NuGet package, no commit/push/deploy, app not run
