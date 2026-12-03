FEATURE PROMPT 15 - Skill Monitor: "Do not track" on the grid context menu (Check new items and Downloads)

Run order: 26 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of any other part of the UI. The only visible change is ONE new item on the context menu, on the two tabs named below. No new tab, no new button, no new column, and no management screen.
- Do NOT install new NuGet packages.
- Do NOT alter Features 10 (IgnoredRoots), 12 (Support .md), or 14 (three pies). The new behavior only ADDS an exclusion layer.
- If MSB3026 / MSB3027 (locked file) appears, only report it. Do NOT kill processes.
- Comments and identifiers in American English; user-facing text in American English.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Already executed: Initial 1-2, Feature 3 (grid context menu), Feature 4 (Open this folder...), Feature 10 (IgnoredRoots), and preferably Features 7-8 (Downloads) and 12 (Support .md). Downloads is optional for Discovery, but if present it must follow the rules below.
- Feature 10 ignores whole vendor ROOTS. This prompt ignores specific FILES the user picks from the grid.

Problem: some individual files create permanent noise (a support .md the user never wants to see again, or a Downloads .md that is not SKILL.md). There is no way to stop monitoring one exact path without ignoring a whole folder.

Goal: a "Do not track" option on the context menu. After the user confirms, the Monitor stops monitoring that exact file: it leaves the inventory and is never recreated by scan, re-scan, or watcher.

- Mode: autonomous agent, end to end. Maximum 3 build-and-test cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Do not track ===
Where the Check new items and Downloads context menus are built, and which helper opens files/folders today : FOUND (paths)
The single decision point where IgnoredRootMatcher (Feature 10) is consulted by the scanner and the watcher : FOUND (file, method)
How the Downloads tab obtains its items (SQLite inventory vs live folder listing), if the tab exists : FOUND (path) | NOT PRESENT
Where IgnoredRoots.json is resolved and how Feature 10 cleanup removes rows and creates a backup : FOUND (paths)
Test project : FOUND (path)
===================================
If a mandatory item is MISSING (menu, scope rules, or IgnoredRoots store), stop and report before changing anything. If Discovery diverges from the description below, report the divergence before coding.


SCOPE

WHERE IT APPEARS

1. Tab "Check new items": for any selected item (SKILL.md or another .md).
2. Tab "Downloads" (if present): ONLY for .md files that are NOT SKILL.md. Rule: Path.GetFileName(path) compared to "SKILL.md" case-insensitively. If the selection contains ANY SKILL.md, the item stays visible but DISABLED, with a short tooltip: "SKILL.md cannot be ignored on this tab". If the selection has no SKILL.md, it is enabled.
3. On every other tab (Items by Folder, Search, Tree Skills, Time-line, Info): do NOT add the item. Confirm those menus stay identical.

BEHAVIOR

1. Scope: the ignored entry is the EXACT file (full path, normalized, case-insensitive, equivalent separators). It is NOT a prefix, NOT a folder, and NOT "every file with the same name". A sibling stays monitored. The same name in another folder stays monitored. A renamed or moved file counts as a new file (and can appear again).
2. Persistence: new file IgnoredFiles.json, in the SAME folder where the app already stores IgnoredRoots.json (reuse the same data-directory resolution), with a list of full paths. Simple versioned schema (for example `{ "version": 1, "files": [ ... ] }`). Atomic write (temp file + move). If the JSON is missing, empty, or corrupt: treat as an empty list, log a WARNING, and do NOT overwrite the corrupt file without first copying it to .bak. With no management screen, the JSON is how the user undoes the action: edit the file by hand and restart the app.
3. Immediate effect when the user confirms, for each selected eligible file:
   a) add it to IgnoredFiles.json;
   b) remove from SQLite the rows for that path (SkillItem and any dependent tables Feature 10 already cleans; reuse that removal path instead of duplicating);
   c) back up SQLite BEFORE removing, reusing the existing InventoryDatabaseBackup (or equivalent), and ONLY if there are rows to remove (same gate as Feature 10);
   d) refresh the tab list, the "Items" and "Pending" status-bar counters, and the Info tab (the same refresh already used after inventory changes);
   e) do NOT show a success MessageBox. Show ONE confirmation first ("Stop monitoring N file(s)? They will leave the inventory.") with Yes/No; No cancels everything with no side effects.
4. Ongoing effect: FileSystemScanner (initial scan and Re-scan) and the watcher service (create / change / rename events) must skip any path present in IgnoredFiles. The check belongs at the single monitoring decision point where SkillScopeRules / IgnoredRootMatcher are already consulted, not scattered. An ignored file that is changed or recreated at the same path stays ignored.
5. Precedence: IgnoredRoots (Feature 10) and IgnoredFiles combine; either one excludes.
6. Multi-select: if the grid supports multiple rows, the action applies to all selected ones. On Downloads, disable the item if any selected row is SKILL.md. On Check new items, every selected .md is eligible.
7. Downloads: discover how the tab loads its items (database or live file system) and ensure the ignored file disappears from the list and does not return on the next refresh. If the tab lists the Downloads folder directly without going through the inventory, apply the IgnoredFiles filter on that source as well.
8. Do not fail when the path is not absolute or the file no longer exists: still record the path (the file may have been deleted) without raising an error.


RESTRICTIONS

- No behavior change beyond what is described.
- No settings screen; the JSON is edited by hand.
- Do not change Features 10, 12, or 14.
- Do not refactor beyond what is necessary. No hard-coded machine paths.


MANDATORY TESTS (in `Tests\SkillMonitor.Tests`; each must FAIL if the logic is inverted)

- File matcher: the same path with different casing and separators matches; a sibling does NOT; the same name in another folder does NOT; a folder prefix does NOT; a trailing separator or surrounding spaces does not break matching.
- Persistence: write and read back; atomic write leaves no partial file; corrupt JSON -> empty list + .bak copy + original not overwritten without backup; missing JSON -> empty list.
- Scanner: an ignored file does not enter the inventory on scan or re-scan; a sibling does.
- Watcher: create and change events on an ignored file do not create a row or change status; the same events on a sibling do.
- "Do not track" action: removes only the rows for that file (other paths remain), backs up only when there are rows, and is idempotent (running twice neither fails nor duplicates the JSON entry).
- Tab eligibility (pure function, no WinForms): Check new items accepts SKILL.md and other .md; Downloads accepts .md that is not SKILL.md; Downloads rejects SKILL.md in any casing (skill.md, Skill.MD); a mixed Downloads selection is rejected as a whole.
- Regression: Features 10, 12, and 14 keep passing (the previous suite stays green).
- Every positive case has an equivalent negative case; a test that passes with any input is wrong.


DELIVERABLE

1. Discovery report (FOUND/MISSING with paths), including any divergence.
2. List of created and changed files and a summarized diff.
3. Clean build with the absolute path of the csproj: 0 errors, no new warnings.
4. dotnet test result with counts.
5. Context-menu item list per tab, before and after, proving only the two tabs changed.
6. Exact path where IgnoredFiles.json is written and a sample payload (fictional path).
7. Notes for the maintainer (risks, decisions, questions). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] "Do not track" only on Check new items and Downloads
- [ ] Downloads: disabled when the selection includes SKILL.md; enabled only for other .md files
- [ ] Scope = exact file; siblings and same-name files elsewhere stay monitored
- [ ] IgnoredFiles.json is atomic, tolerant of corruption, beside IgnoredRoots.json
- [ ] Scanner and watcher skip ignored files at the single decision point
- [ ] SQLite backup before removal, only when there are rows
- [ ] Yes/No confirmation before applying; no success MessageBox
- [ ] No other UI changed; Features 10 / 12 / 14 intact
- [ ] Build 0 errors; tests green
- [ ] No commit, no push, no deploy, app not run
