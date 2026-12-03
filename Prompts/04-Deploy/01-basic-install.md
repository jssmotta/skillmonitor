DEPLOY PROMPT 1 - Skill Monitor: basic install and uninstall scripts (data in C:\SkillMonitor)

Run order: 20 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- This prompt CREATES install scripts. It does NOT install anything: do NOT run Install.ps1 or Uninstall.ps1 against the real `C:\SkillMonitor`, and do NOT run the application.
- Do NOT commit and do NOT push. Leave the diff for the maintainer to review.
- Do NOT install new NuGet packages. Do NOT change application code. The only files created or changed are the ones listed in SCOPE.
- The scripts must never need administrator rights, never touch the registry other than removing the app's own "Start with Windows" entry on uninstall, and never delete user data unless explicitly asked.
- All PowerShell files are ASCII-only (no accents, no smart quotes, no emoji), American English, to avoid encoding corruption when files move between machines.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Source in `src\SkillMonitor`, tests under `Tests\`.
- Folder model (everything lives under `C:\SkillMonitor`, which the app already uses as its base folder through SkillMonitorPaths and the SKILLMONITOR_HOME override):

  C:\SkillMonitor\app\          application binaries (replaced on every install)
  C:\SkillMonitor\inventory.db  data (never touched by install)
  C:\SkillMonitor\Disabled\     archived files (never touched by install)
  C:\SkillMonitor\logs\         logs (never touched by install)
  C:\SkillMonitor\DownloadKeywords.json, other settings files (never touched by install)
  C:\SkillMonitor\install.json  install record written by the installer

  The app excludes its whole base folder from monitoring, so the binaries in `app\` are never inventoried.
- Language of code, comments, and messages: American English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if something still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE creating files)

=== Discovery: install ===
SkillMonitor.csproj (TargetFramework, AssemblyName, Version, output type, any publish settings) : FOUND
SkillMonitorPaths (base folder, SKILLMONITOR_HOME override, data file names) : FOUND (path)
Exact name of the HKCU Run value written by the "Start with Windows" tray option : FOUND (path)
Single-instance mutex / signal name (to detect a running instance) : FOUND (path)
Process name of the built executable : FOUND
Existing scripts or folders called Install : FOUND | DOES NOT EXIST
Solution and test project layout : FOUND (paths)
Pester availability notes (Get-Module -ListAvailable Pester) : FOUND | NOT AVAILABLE
===================================
If SkillMonitor.csproj is MISSING, stop and report.


SCOPE

1. Create `Install\Install.ps1` (Windows PowerShell 5.1 and PowerShell 7 compatible, `Set-StrictMode -Version Latest`, `$ErrorActionPreference = 'Stop'`, `SupportsShouldProcess` so -WhatIf works).
   Parameters:
   - `-Root` (default `C:\SkillMonitor`): the base folder.
   - `-Configuration` (default `Release`).
   - `-SelfContained` (switch): publish self-contained so no .NET runtime is required on the machine. Default is framework-dependent.
   - `-SourceDir` (optional): use an already published folder instead of running `dotnet publish` (used by tests and by people who download a release zip).
   - `-ShortcutDir` (default: the per-user Start Menu Programs folder): where the shortcut is created.
   - `-NoShortcut` (switch), `-Launch` (switch; default is NOT to launch), `-Force` (switch).
   Behavior:
   a. Prerequisite checks with clear messages: Windows; the Root parent is writable; when publishing, the .NET SDK found by `dotnet --version` satisfies the project's TargetFramework; when framework-dependent and `-SourceDir` is used, check that the matching .NET Desktop Runtime is installed (`dotnet --list-runtimes`) and warn (not fail) if it cannot be determined.
   b. If Skill Monitor is running (process name from Discovery), refuse with the message "Skill Monitor is running. Exit it from the tray menu and run the installer again." unless `-Force` is given, in which case stop that process.
   c. Publish to a staging folder `<Root>\app.new` (`dotnet publish src\SkillMonitor\SkillMonitor.csproj -c <Configuration> -o <staging>`, with `--self-contained` per the switch), or copy `-SourceDir` into it. Resolve the repository root from the script location; no fixed paths.
   d. Swap: move the current `<Root>\app` to `<Root>\app.old`, move staging to `<Root>\app`, delete `app.old`. If anything fails after the move, restore `app.old` and report. A failed install must leave the previous version working.
   e. Create `<Root>` and nothing else inside it besides `app\` and `install.json`. Never create, change, or delete `inventory.db`, `Disabled\`, `logs\`, or settings files (the app creates its own data on first run). An upgrade therefore keeps all data.
   f. Create the shortcut `Skill Monitor.lnk` in `-ShortcutDir` pointing to `<Root>\app\SkillMonitor.exe` (use the executable name from Discovery) with the working directory set to `<Root>\app`.
   g. Do NOT enable "Start with Windows": that is the user's choice in the tray menu.
   h. Write `<Root>\install.json` with: product name, version (from the built assembly), install date (UTC, ISO 8601), the install path, and whether it is self-contained.
   i. Print a short summary (what was installed, where the data lives, how to start, how to uninstall). Exit code 0 on success, non-zero on failure.
   j. Idempotent: running it twice produces the same result.

2. Create `Install\Uninstall.ps1` (same style and conventions).
   Parameters: `-Root` (default `C:\SkillMonitor`), `-ShortcutDir`, `-RemoveData` (switch), `-Force` (switch).
   Behavior:
   a. Refuse when Skill Monitor is running unless `-Force` (same message pattern as the installer).
   b. Remove `<Root>\app`, `<Root>\install.json`, and the shortcut.
   c. Remove the app's own HKCU Run "Start with Windows" value if it exists (exact value name from Discovery). No other registry change.
   d. Keep ALL data by default (inventory, Disabled\, logs, settings) and say so in the summary.
   e. With `-RemoveData`: ask for an explicit confirmation by requiring the user to type the word DELETE (or use `-Force` together with `-RemoveData` for unattended use), then remove the data files and folders under `<Root>`, and finally remove `<Root>` if it is empty. The files in `Disabled\` are the user's archived skill files: the confirmation text must mention them.
   f. Never delete anything outside `<Root>` other than the shortcut and the Run value.

3. Create `Install\README.md` (English): requirements (Windows 10/11, .NET 11 SDK to build or Desktop Runtime to run unless self-contained), install from source (`powershell -ExecutionPolicy Bypass -File Install\Install.ps1`), install from a published folder, upgrade, uninstall, where data lives, how to move the data folder with SKILLMONITOR_HOME, and the folder model above.

4. Update the repository root `README.md`: add or refresh a short "Install" section that points to `Install\README.md` and states the `C:\SkillMonitor` data location. Change nothing else in it.

5. Tests: create `Tests\Install\Install.Tests.ps1` using Pester 5, only if Pester 5 is available; otherwise create the file anyway and report that it could not be run. All tests use a temporary Root and a temporary ShortcutDir and a fake `-SourceDir` containing a dummy SkillMonitor.exe; no test touches the real `C:\SkillMonitor`, the real Start Menu, the real registry Run key, or runs `dotnet publish`. Cover: fresh install creates app\, install.json, and the shortcut; a second install replaces app\ and keeps data files intact; a failure while swapping restores the previous app\; install refuses when the process is reported running (inject the process check through a function or parameter so it can be faked) and succeeds with -Force; uninstall keeps data by default; uninstall -RemoveData with the confirmation removes data; uninstall never touches anything outside the Root; -WhatIf changes nothing. Each test must fail if the logic is inverted.

6. If the ASCII rule or American English rule is violated anywhere in the new files, fix it (check with a search for non-ASCII characters).


RESTRICTIONS

- Do not change application code, the solution, or other prompts.
- Do not add packages. Do not add an MSI or any installer technology: the "basic install" is scripts only.
- Do not run the installer against the real machine state.
- Do not refactor beyond what is necessary. No hard-coded paths other than the documented default `C:\SkillMonitor`, which appears only as the default value of the `-Root` parameter and in the README.


DELIVERABLE

1. Discovery report.
2. List of created and changed files (with the diff of the README).
3. Output of a PowerShell syntax check of both scripts (for example `[System.Management.Automation.Language.Parser]::ParseFile`) and of the non-ASCII search; Pester output if available (temporary folders only).
4. Notes for the maintainer: decisions, the exact Run value name found, how to cut a release zip for `-SourceDir`. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Install.ps1 and Uninstall.ps1 created; ASCII only; -WhatIf supported
- [ ] Binaries in C:\SkillMonitor\app; data never touched by install; upgrade keeps data
- [ ] Failed swap restores the previous version
- [ ] Refuses to run while the app is running unless -Force
- [ ] No admin rights; no Start with Windows enabled by the installer
- [ ] Uninstall keeps data by default; -RemoveData needs explicit confirmation
- [ ] Install\README.md and root README Install section
- [ ] Pester tests use temporary folders only
- [ ] No commit, no push; the installer was not run against the real machine
