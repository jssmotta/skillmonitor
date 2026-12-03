FEATURE PROMPT 6 - Skill Monitor: "Cancel" button in Edit and "Mark item as seen" (mark as seen only by button)

Run order: 19 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of anything in the UI beyond what this prompt describes.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.
- The Cancel button NEVER writes to disk.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Today, in the Edit panel (SkillEditorControl), the bar has: Save (disabled when there is no change), Reload, "Open containing folder", and the file name. There is no button to DISCARD unsaved changes.
- Today, in the "Check new items" tab (and "Downloads", if it exists), the top bar has "Mark all as seen" and "Refresh", and SELECTING an item automatically marks it as Seen (the bold goes away, the row stays until "Refresh"). Decision: from now on, mark as seen ONLY through the button.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Edit Cancel + Mark item as seen ===
SkillEditorControl (button bar, "modified" state and "*" indicator, loaded/saved base text, "changed on disk: Reload / Keep mine" notice, question when switching items with modified text) : FOUND (path)
Where selecting an item marks it Seen (list ALL points: SkillGridControl, SkillSplitView, per-tab/mode handlers) and in which tabs this happens today : FOUND (paths)
Top bar of the Check new items and Downloads tabs ("Mark all as seen", "Refresh") : FOUND (paths)
Existing "Mark all as seen" logic (service, event stored in Events, Pending update in the status bar, tray tooltip and blinking, "Downloads (N)" counter) : FOUND (paths)
Does the Downloads tab exist? : YES | NO
ThemeManager (buttons) : FOUND (path)
Test project : FOUND (path)
===================================
If SkillEditorControl or the "Mark all as seen" logic is MISSING, stop and report.


SCOPE

PART A - "CANCEL" BUTTON IN EDIT

A1. New "Cancel" button in the SkillEditorControl bar, right after "Save". Final order: Save, Cancel, Reload, Open containing folder.
A2. Both are always visible. "Save" and "Cancel" are only ENABLED when there is an unsaved change (the same condition that today enables Save and shows the "*"). With the text equal to the saved text, both are disabled.
A3. Cancel discards the unsaved changes: it restores in the editor exactly the base text (the text at the last load or the last Save), WITHOUT reading or writing the disk, preserving the already detected encoding and line-ending configuration; clears the "*" indicator; puts the cursor at the start and keeps the scroll at the top. No confirmation window.
A4. After a Save, the base text becomes the saved text (Cancel right after saving is disabled, nothing to discard).
A5. "Reload" stays exactly as it is today (reloads from disk), as do the changed-on-disk notice ("Reload" / "Keep mine") and the question when switching items with modified text. If the changed-on-disk notice is on screen, Cancel does not close it and does not change its choice.
A6. Tooltips: Save = "Save (Ctrl+S)"; Cancel = "Discard unsaved changes". Light and dark theme through ThemeManager tokens; same style and height as the existing buttons; DPI scaling. Ctrl+S stays the same.

PART B - "MARK ITEM AS SEEN" (mark as seen only by the button)

B1. In the "Check new items" and "Downloads" tabs (the latter only if it exists): selecting an item NO LONGER marks it as Seen. The item remains New or Changed, in bold, counting in Pending, in the tray, and in the "Downloads (N)" counter, until the user marks it. Remove the automatic marking on selection only for these two modes. In the other tabs (Items by Folder, Search, Tree Skills) the behavior does NOT change; if Discovery shows that selection also marks there, keep it as it is.
B2. New "Mark item as seen" button in the top bar of those two tabs, next to "Mark all as seen" (order: Mark item as seen, Mark all as seen, Refresh). Tooltip: "Mark the selected item as seen".
B3. Enabled only when an item is selected whose Status is New or Changed; disabled with no selection or with a Seen, Archived, or Missing item. The enabled state follows the selection and status changes.
B4. On click: the selected item becomes Seen through the SAME logic and the same Events record as "Mark all as seen" (reuse the service; do not duplicate). Immediate effects: the bold goes away, Pending in the status bar decreases, the tray tooltip and blinking update, the "Downloads (N)" counter and the tab color recalculate. The row stays in the list until "Refresh" (as already happens). Selection and scroll position are kept; nothing is opened or switched.
B5. "Mark all as seen" and "Refresh" stay exactly as they are today.
B6. The default opening of the detail panel (a Changed item opens in Diff, the others in Edit) and the rest of the selection behavior do not change; selection just stops marking as seen.
B7. Light and dark theme through ThemeManager tokens; same style as the neighboring buttons; DPI scaling.


RESTRICTIONS

- Do not change the scanner, watcher, archiving, rename, Risk, Info, Time-line, the context menu, or the "Mark all as seen" service beyond reusing it.
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`; pure logic/services, no real window):
  1. Editor state: clean = Save and Cancel disabled; modified = both enabled; Cancel restores the exact base text (including CRLF/LF line endings and BOM preserved) and returns to the clean state without writing to disk (verify no file was touched); after Save the base text is updated and Cancel is disabled; Reload and Cancel are independent; switching items with modified text still asks.
  2. Selection: selecting a New or Changed item in the Check new items and Downloads modes does NOT change the Status; in the other tabs the previous behavior is kept.
  3. Button enabling: no selection = disabled; New/Changed = enabled; Seen/Archived/Missing = disabled.
  4. Click: Status becomes Seen, a single event in Events, Pending decreases by 1, the "Downloads (N)" counter/color and the tray state are recalculated, "Mark all as seen" still marks everything.
  Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report (include the points where selection used to mark as seen and what was changed in each).
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path) and the full dotnet test output: 0 errors, 0 new warnings, tests green.
4. Notes for the maintainer. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Cancel between Save and Reload; both visible and enabled only with a change
- [ ] Cancel restores the base text without touching the disk; encoding and line endings preserved
- [ ] Reload, the changed-on-disk notice, and the question when switching items unchanged
- [ ] Selecting NO LONGER marks as seen in Check new items and Downloads; other tabs the same
- [ ] "Mark item as seen" enabled only for a selected New/Changed item, uses the same logic as "Mark all as seen"
- [ ] Pending, tray, and "Downloads (N)" update when marking
- [ ] Light and dark theme; DPI
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
