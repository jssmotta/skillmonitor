UI PROMPT 1 - Skill Monitor: "Tree Skills" tab (folder tree of the inventory)

Run order: 4 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of any existing UI beyond what this prompt describes. The "Check new items", "Items by Folder", and "Search" tabs, the grid, the editor, the diff, the Risk view, and the status bar stay exactly as they are.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Source in `src\SkillMonitor`, tests in `Tests\SkillMonitor.Tests`.
- Already executed: Initial 1-2 and Feature 1 (AI risk analysis).
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

Read the existing code and follow its patterns (names, namespaces, UserControl style, data access, thread handling).

=== Discovery: Tree Skills ===
csproj : FOUND (path)
SkillTabsControl : FOUND (path) - how tabs are added
SkillSplitView : FOUND (path)
SkillGridControl : FOUND (path) - modes and how a mode defines the data source
"Items by Folder" tab : FOUND (path) - how "Show archived" works there
Event that signals inventory changes : FOUND (path)
Archive/restore logic reachable from the grid : FOUND (path)
Test project : FOUND (path)
===================================
If the csproj or SkillTabsControl is MISSING, stop and report.


SCOPE

1. New "Tree Skills" tab in SkillTabsControl, positioned after "Search". Final order: Check new items, Items by Folder, Search, Tree Skills. (The "Info" tab comes in a later prompt; do not create it now.)

2. Layout: a splitter with a TreeView on the left (about 22% of the width, user-resizable) and, on the right, the same SkillSplitView (grid 30% + detail 70%) used in the other tabs, reusing SkillGridControl in a mode of its own for this tab. Do not duplicate the grid. Include the "Show archived" checkbox (default off), like the one in "Items by Folder".

3. Content and behavior of the tree
   1. The tree is built from the INVENTORY (SQLite), not from the disk. Use each item's original folder (the same one the grid shows in Original path, even for archived items).
   2. Real folder hierarchy, starting at the drive (C:\), pruned: only branches that contain at least one item appear. Active items only, unless "Show archived" is on.
   3. Node text: "name (N)", where N = total number of items in that node and in all its subfolders. Alphabetical order, case-insensitive.
   4. Clicking a node loads in the grid all items of that node and of its subfolders (recursive). The grid keeps the current sorting and columns; selecting a row opens the item in the detail panel as in the other tabs.
   5. When opening the tab, expand to the first level and select the first node.
   6. When the inventory changes (use the existing event), rebuild the tree in the background, apply it with BeginUpdate/EndUpdate, and preserve expanded nodes and the selected node (key = full path). If the selected node no longer exists, select its parent.
   7. Archive/restore from this tab's grid uses the same existing logic. Do not create new archiving logic.


RESTRICTIONS

- Follow the existing UserControl patterns (one control per responsibility; MainForm stays thin).
- No hard-coded paths: reuse the path constants/settings the app already has.
- Do not change the scanner, watcher, archiving, editor, or diff.
- Do not refactor beyond what is necessary.
- Tests (in `Tests\SkillMonitor.Tests`): build the tree from a list of paths (pruning, recursive counting, alphabetical case-insensitive order, archived excluded unless requested, item count of a node equals the sum of its children plus its own items). Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path): 0 errors and 0 new warnings. Output of dotnet test.
4. Notes for the maintainer (decisions made, points of attention). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] No new packages
- [ ] Tree Skills reuses SkillSplitView and SkillGridControl (no duplicated grid)
- [ ] Tree built from the inventory, pruned, with recursive counts
- [ ] Tree rebuild in the background preserves expanded and selected nodes
- [ ] Existing tabs unchanged in behavior
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
