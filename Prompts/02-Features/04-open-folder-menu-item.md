FEATURE PROMPT 4 - Skill Monitor: "Open this folder..." option in the grid context menu

Run order: 10 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the UI beyond what this prompt describes.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.
- Do NOT create new folder-opening logic: reuse the one from the editor's "Open containing folder" button.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Feature prompt 3 already created the context menu (ContextMenuStrip) in SkillGridControl with "Rename" and "Archive" / "Restore". This prompt adds ONE option to that menu. If that menu does not exist, stop and report.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Open this folder ===
Context menu in SkillGridControl (Feature 3) : FOUND (path)
Logic of the "Open containing folder" button (SkillEditorControl or wherever it is) : FOUND (path, method) - what it does with an active item and with an archived item
Test project : FOUND (path)
===================================
If the menu or the existing logic is MISSING, stop and report.


SCOPE

1. Add to the SkillGridControl context menu the item "Open this folder...", right below Rename and Archive/Restore, separated from them by a separator.
2. When clicked, it runs exactly the same behavior as the editor's "Open containing folder" button (opens Explorer on the item's folder, with the file selected, if the existing logic already does that). Extract the existing logic into a shared method/service, called by both the button and the menu, without duplicating code and without changing the button's behavior.
3. Applies to active and archived items, in every tab that uses SkillGridControl (Check new items, Items by Folder, Search, Tree Skills, and Downloads, if present), keeping what the existing logic already decides for an archived item.
4. If the folder or the file no longer exists, or Explorer cannot be started: a short message to the user ("The folder was not found.") and nothing breaks. The path is passed as a process argument, with quotes handled, never concatenated into a shell command line.
5. Theme: the new item respects the ThemeManager (light and dark) like the other menu items.


RESTRICTIONS

- Do not change anything beyond the grid menu and the extraction of the open-folder logic.
- No hard-coded paths. Do not refactor beyond what is necessary.
- If a test project exists and building the open command is pure (path -> arguments), create a test for it (path with spaces, accents, and quotes). If the logic is not testable without starting a process, do not force it.


DELIVERABLE

1. Discovery report.
2. List of changed files, with a before/after diff.
3. Build output (dotnet build of the csproj, absolute path): 0 errors and 0 new warnings. Full dotnet test output.
4. Notes for the maintainer. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] "Open this folder..." item below Rename and Archive/Restore, with a separator
- [ ] Same logic as the "Open containing folder" button, no duplication, button unchanged
- [ ] Works in every tab that uses SkillGridControl, for active and archived items
- [ ] Missing folder or Explorer failure handled with a message
- [ ] Light and dark themes covered
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
