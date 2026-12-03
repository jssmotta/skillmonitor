# Manual validation checklist

Run these by hand after the agent finishes the matching prompt. Tick what you verify.

## Core (Initial 1)

- [ ] First run: initial scan finishes, the icon stays gray or green, no toast.
- [ ] Create a new `SKILL.md` somewhere on `C:\`: the icon blinks red, a toast appears, clicking it opens "Check new items".
- [ ] Edit a tracked file: it becomes Changed and opens in Diff.
- [ ] Archive a skill: it moves to `C:\SkillMonitor\Disabled\...\SKILL.mdoff`; restore brings it back.
- [ ] Close (X) hides the form; "Exit" in the tray menu quits.
- [ ] A second launch opens the existing window instead of a new process.
- [ ] A junction that points back to a parent folder does not create duplicate items.

## Risk (Features 1)

- [ ] Without `OPENAI_API_KEY` the button is disabled with the message.
- [ ] Nothing is sent until you click "Analyze with AI". Switching items cancels a pending call.

## Theme and tabs (UI 2, 3, 5)

- [ ] Light theme looks like the plain Windows theme; dark theme is readable everywhere (grids, diff, editor, status bar, menus).
- [ ] The theme is applied before the window appears (no flash).
- [ ] Each tab has its own pastel color; the selected tab has the accent stripe; keyboard navigation works.

## Grids (Features 3, 4, UI 4)

- [ ] Right click selects the row and opens the menu; header and empty area show no menu.
- [ ] Rename a skill folder and a regular file; the editor keeps the item; unsaved text is never lost.
- [ ] "Open this folder..." opens Explorer on the right folder.
- [ ] Est. Tokens sorts numerically; "..." appears while the backfill runs and values fill in without flicker.

## Search, Info, Time-line (Features 5, UI 3, 6, 7)

- [ ] From/To filters include the first and last day; "From is after To" shows an empty grid and a notice.
- [ ] Clicking a pie slice opens Search with the same count as the slice.
- [ ] Time-line opens with the newest period on the right; scrolling left loads older periods; zoom keeps the position.

## Downloads (Features 7, 8, 6)

- [ ] A `.md` with a Strong phrase in Downloads turns the tab red, plays the alert sound, and is renamed to `.md.off`.
- [ ] The audio button mutes; a new Strong item un-mutes.
- [ ] "Restore from quarantine" asks for confirmation when the file is Strong.
- [ ] Without the relay URL or secret, nothing breaks and a notice is shown.
- [ ] Selecting an item does not mark it seen; "Mark item as seen" does.
- [ ] Cancel in Edit discards unsaved text without touching the file.

## Custom title bar (UI 8, 9)

- [ ] Drag to the edges and use Win+Arrow keys (Snap).
- [ ] Hover the maximize button and see the Windows 11 Snap Layouts flyout.
- [ ] Maximize with the taskbar visible and in auto-hide; maximize on two monitors.
- [ ] Drag between monitors with different DPI; double-click the bar; drag a maximized window to restore it.
- [ ] Alt+Space, right click on the bar, click and double-click on the icon, Alt+F4 (hides to the tray).
- [ ] Resize from every edge and corner; minimize and restore animations.
- [ ] Light and dark themes; window without focus.
- [ ] The icon in the bar blinks in sync with the tray icon.
- [ ] Setting `UseCustomTitleBar` to false returns to the native title bar.

## Install (Deploy 1)

- [ ] Install creates `C:\SkillMonitor\app` and a Start Menu shortcut; data folders are untouched.
- [ ] Reinstall keeps the inventory.
- [ ] Uninstall keeps data by default; `-RemoveData` asks for confirmation.
