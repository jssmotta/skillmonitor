INITIAL PROMPT 2 - Skill Monitor: write the project Cursor rule (.mdc)

Run order: 2 (see Prompts/README.md)

ABSOLUTE RULE

This prompt creates ONE rule file. Do not edit any other rule, any source code, or any project. No deploy, no publish, no commit, no push. Do not run a build or tests (there is no code in this prompt).


CONTEXT

- Project: Skill Monitor, in `src\SkillMonitor` (WinForms .NET 11, SQLite inventory, monitor of SKILL.md files and .skills folders, diff).
- Change type: a new contextual Cursor rule (alwaysApply: false), scoped to this repository.
- Location: `.cursor\rules\` at the repository root.


SCOPE

1. Discovery (print a short report):
   - List `.cursor\rules\` and report whether numbered files in the NN-*.mdc pattern exist.
   - Check whether a rule about skill monitoring already exists (any file name containing "skill-monitor").
2. Choose the file name:
   - If the folder uses numbering NN-*.mdc: use the next free number and the name NN-skill-monitor.mdc.
   - Otherwise: use skill-monitor.mdc.
   - If a file on the same subject already exists: do NOT overwrite; write it with the suffix -new and say so in the report.
3. Write the file with EXACTLY the content between the BEGIN and END lines below (without the BEGIN and END lines). Use UTF-8 without BOM, LF line endings, and no tab characters.
4. Validate: frontmatter with description, globs, and alwaysApply; fewer than 100 lines; no tabs.


===== BEGIN .mdc =====
---
description: Skill Monitor conventions (Windows tray app that monitors SKILL.md files and .skills folders; SQLite inventory, WinForms UI, diff and versions)
globs:
  - "src/**/*.cs"
  - "src/**/*.csproj"
  - "Tests/**/*.cs"
alwaysApply: false
---

# Skill Monitor - conventions

Applies to everything under src\ and Tests\. Code and comments in American English; UI text in English.

## Monitoring scope
- Item = any file inside a ".skills" folder OR any SKILL.md in any folder of drive C:\.
- D:\, E:\ (and any other drive) are out of scope. Do not widen without an explicit request.
- The first full scan is a silent baseline (Status Seen, no toast, no blinking). Only items that appear afterwards are New.
- Never follow reparse points (junctions, symlinks). Discard paths that pass through one.

## Watchers
- Root watchers (C:\Users and the ExtraWatchRoots setting): NotifyFilter FileName | DirectoryName only, with name Filters. Never watch LastWrite at a root.
- Modifications: one watcher per monitored folder (.skills recursive; parent of SKILL.md non-recursive).
- Every event goes through a debounce (2 s per path) and waits for the file to unlock before reading.
- Every write, move, rename, or restore done by the app itself is registered in the SelfWriteRegistry BEFORE it happens.
- A buffer overflow (Error) schedules a reconciliation, at most once every 5 min per target.

## Archive, restore, rename
- Never delete a user file. Archive = move the .md to the Disabled folder mirroring the original path (without the drive letter) with the .mdoff extension.
- Restore never overwrites: if the destination exists, warn the user.
- Disk and database must stay consistent: if the move fails, do not update the database; if the database fails after the move, undo the move.
- The editor preserves the original encoding and line endings. "Load version into editor" never writes directly to the file.

## Versions and diff
- Versions only for text up to 2 MB with no NUL byte; GZip content in SQLite; 20 versions per item.
- Insert a version only when the hash changes. Compare lines behind IDiffService, normalizing CRLF x LF.
- Never write the content of monitored files to a log.

## UI (WinForms)
- One UserControl per responsibility; the Form has no business rules (Presenter or ViewModel).
- No .Result or .Wait on the UI thread; return to the UI through SynchronizationContext. Never read files or query SQLite on the UI thread.
- The grid never reads files and never computes tokens; it only displays inventory data.
- The form never opens by itself: only by clicking the toast, the icon, or the menu.
- The grid is always sortable by Created and Modified by DateTime value, and numeric columns sort by number.
- New controls take colors from the ThemeManager tokens; never fixed colors. The light theme is the default and must not change appearance.

## Privacy and AI
- AI risk analysis runs only when the user clicks the button. Never automatic, never in batch.
- Secrets are redacted before anything is sent. API keys are read only from environment variables and are never stored in SQLite, logs, exceptions, or the UI.

## Data and paths
- Every path lives in SkillMonitorPaths (base C:\SkillMonitor, override SKILLMONITOR_HOME). If a path does not fit, tell the developer in the report instead of hard-coding it.
- SQLite in WAL mode; schema versioned by PRAGMA user_version with idempotent migrations; dates in UTC in the database and local time on screen.
- All tests live under Tests\ (xUnit). Tests never touch the real user folders, the real Downloads folder, the network, or play sounds.

## Forbidden without an explicit request
- Deploy, publish, installation, a service, or a scheduled task.
- New NuGet packages beyond Microsoft.Data.Sqlite, DI, Logging, and DiffPlex.
- Network access at runtime (the only exceptions are the explicit AI risk call and the optional notification relay).
- Commit or push.

## Examples
Wrong: new FileSystemWatcher(@"C:\") with NotifyFilter LastWrite and IncludeSubdirectories.
Right: root watcher with FileName | DirectoryName and Filters only; LastWrite only on per-folder watchers.

Wrong: File.Move(src, dst) and then repo.Update(...), without registering the move.
Right: selfWrites.Register(src) and Register(dst); move; update the database; undo the move if the database fails.

Wrong: var db = @"C:\SkillMonitor\inventory.db"; scattered through the code.
Right: SkillMonitorPaths.InventoryDb.
===== END .mdc =====


RESTRICTIONS

- Create only the rule file. Do not alter other rules or code.
- Do not commit or push. The maintainer decides after seeing git status.


DELIVERABLE

1. Discovery report (files found, numbering pattern).
2. Final path and name of the written file.
3. The first 12 lines of the written file and the line count.
4. Output of `git status --short`.


CHECKLIST

- [ ] Only one file created
- [ ] Frontmatter with description, globs, and alwaysApply: false
- [ ] Fewer than 100 lines, no tabs
- [ ] No commit, deploy, or publish
