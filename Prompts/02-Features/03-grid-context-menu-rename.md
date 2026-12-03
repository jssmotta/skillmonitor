FEATURE PROMPT 3 - Skill Monitor: grid context menu (Rename / Archive / Restore) and removal of the Archive column

Run order: 8 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the UI beyond what this prompt describes.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.
- Do NOT create new archive/restore logic: reuse what the icon column uses today.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Already executed: Initial 1-2, Features 1-2, UI 1-3 (Tree Skills, Dark theme, Info tab). All grids (Check new items, Items by Folder, Search, Tree Skills) use SkillGridControl. The change is made ONCE there and applies to every tab.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

Read the existing code and follow its patterns. Report in this format:
=== Discovery: Grid context menu ===
SkillGridControl : FOUND (path) - columns, Archive column, click handling on it
Archive and restore logic used by the icon column : FOUND (path, methods)
"Self-write" mechanism (so the watcher ignores changes made by the app itself) : FOUND (path)
Watcher and how it reacts to rename/move/delete : FOUND (path)
Path update in the inventory (items, versions, events) : FOUND (path) | DOES NOT EXIST (must be created)
Persistence of grid column layout (if any) : FOUND | DOES NOT EXIST
ThemeManager and menu renderer (Dark theme) : FOUND (path)
Test project : FOUND (path)
===================================
If SkillGridControl or the archive logic is MISSING, stop and report.


SCOPE

1. Remove the "Archive" (icon) column from ALL grids: column, header, archive/restore icons, click handling, and any width/order adjustment that depends on it. The remaining columns, the sorting, and the selection behavior stay as they are. If the app persists a column layout, tolerate an old layout that still mentions the column (ignore it without error).

2. Context menu (ContextMenuStrip) in SkillGridControl, opened with the right mouse button over an item row:
   - Before opening, the row under the cursor becomes the selected row (DataGridView does not do this by itself), with the same effect as a normal click selection (loads the item in the detail panel).
   - Right click on the header or on an empty area: no menu.
   - Also opens with the menu key / Shift+F10 over the selected row.
   - Active items: "Rename" and "Archive".
   - Archived items (when "Show archived" / "Include archived" is on): "Restore" (in place of "Archive"; without it the user would lose the only way to restore). "Rename" is disabled for an archived item.
   - "Archive" and "Restore" call exactly the existing logic (the same one the icon column called), with the same behavior: archiving only applies to an active .md; the file goes to the Disabled folder with the .mdoff extension; the row updates as it already did. If "Archive" does not apply to the item (it is not a .md), the menu item is disabled.
   - Identical behavior in every tab that uses SkillGridControl.

3. Rename (new feature)
   a. What gets renamed:
      - SKILL.md item: renames the skill FOLDER (the skill name is the folder name). The SKILL.md file itself is NEVER renamed.
      - Any other file: renames the file, keeping the folder.
      - Always inside the same parent directory (this is not a move). The dialog text makes clear what will be renamed: "Rename skill folder" or "Rename file".
      - The content of the files is NOT changed (including the frontmatter name field). The dialog shows the note "The name inside SKILL.md is not changed." for a skill folder.
   b. Simple modal dialog (small Form, Dark theme respected through ThemeManager): label with the current name, TextBox filled with the current name and selected, OK and Cancel buttons, Enter confirms, Esc cancels.
   c. Validation before renaming, with a clear message inside the dialog and without closing: empty or only spaces; characters invalid for a Windows file/folder name; reserved names (CON, PRN, AUX, NUL, COM1-9, LPT1-9); ending with a dot or a space; equal to the current name (OK disabled); an item with that name already exists in the same directory (case-insensitive comparison); final path above the Windows limit.
   d. Execution:
      - Rename through System.IO (Directory.Move or File.Move) inside the same parent directory.
      - Register the operation in the self-write mechanism BEFORE renaming, so the watcher does not treat it as a new/removed file and does not generate a New item or erase history.
      - Update the inventory in the SAME logical operation: path/folder/name of all affected records (for a skill folder: all items under the folder; for a file: that item), preserving Status, creation dates, version history, risk analyses (RiskAnalyses is keyed by Sha256 and does not change), and other data. Use a SQLite transaction: if the database fails, undo the rename on disk; if the rename on disk fails, do not change the database.
      - File or folder in use (IOException/UnauthorizedAccessException): friendly message ("The file or folder is in use or access was denied") and nothing changed.
      - If the item is open in the editor with UNSAVED changes: ask before ("Save changes first?" / discard / cancel) using the pattern the app already uses when switching items; never lose text. After renaming, the editor and the detail panel keep pointing to the item through the new path (the status bar shows the new Original path).
      - After renaming, the grid of the current tab refreshes keeping the item selected; the other tabs (including the Tree Skills tree and the Info tab) refresh through the inventory-change event that already exists.
   e. Run off the UI thread when several files are involved; update the UI only on the UI thread. A short single-file operation may be synchronous if the app already does that for archiving.

4. Theme: the ContextMenuStrip and the rename dialog use the ThemeManager (light theme identical to the current Windows default; dark theme with the palette colors) and react to a theme switch while the app is open.


RESTRICTIONS

- Reuse as much as possible of what exists (archive/restore, self-write, inventory event, dialog pattern). Do not duplicate logic.
- Do not change the scanner, watcher, editor, diff, Risk, Tree Skills, or Info beyond what is strictly necessary for this scope (for example, the watcher may only be touched if the existing self-write does not cover a folder rename; in that case, report in the Deliverable what changed and why).
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`): name validation (each rule of item 3c); new path calculation (skill folder vs regular file; SKILL.md never renamed); inventory update after rename in a temporary SQLite database (all items under the folder updated, Status/dates/versions preserved, rollback when the disk fails). Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path): 0 errors and 0 new warnings. Full dotnet test output (no new ignored tests).
4. List of every code point that referenced the Archive column and what was done in each.
5. Notes for the maintainer (decisions made, points of attention). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Archive column removed from all grids; no other column/sorting changed
- [ ] Right click selects the row before opening the menu; header and empty area have no menu
- [ ] Menu: Rename + Archive (active) or Restore (archived); Rename disabled for archived
- [ ] Archive/Restore use the existing logic
- [ ] SKILL.md never renamed; renaming a skill renames the folder
- [ ] Self-write registered first; the watcher does not generate a New item or lose history
- [ ] Inventory updated in a transaction; rollback consistent with disk
- [ ] Unsaved text in the editor is never lost
- [ ] Menu and dialog respect light and dark themes
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
