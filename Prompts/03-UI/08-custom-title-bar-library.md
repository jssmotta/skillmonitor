UI PROMPT 8 - SkillMonitor.Controls: custom title bar (ChromeForm + TitleBar)

Run order: 17 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run any application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- This prompt changes ONLY the SkillMonitor.Controls library and its tests (in the existing `Tests\SkillMonitor.Tests`). Do NOT change the Skill Monitor app: applying the title bar is UI prompt 9.
- Do NOT use FormBorderStyle.None. The native Windows frame (shadow, Aero Snap, Windows 11 Snap Layouts, animations, system menu) must be preserved: the technique is to keep the native frame, remove the visual title bar (handling WM_NCCALCSIZE), and answer WM_NCHITTEST.
- Do NOT install new NuGet packages. Manual P/Invoke, isolated in an internal class (follow the interop pattern the repository already uses, LibraryImport or DllImport; find out in Discovery).
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- SkillMonitor.Controls already exists (UI 5) with ColorTabControl and the ColorTabStyle type (the host delivers the neutral colors; the library does not know the app's ThemeManager). Follow the same API style.
- Decisions for this bar:
  1. Target platform: Windows 11 (build 22000 or later). Windows 11-only features (rounded corners, border color) must fail silently on older versions, without exception.
  2. Dark theme: black background, slightly different from the black of the window body; WHITE text and icons.
  3. Light theme: the default Windows color (SystemColors) with the default Windows text color (SystemColors). No invented light color.
  4. DPI: height of 48 in logical pixels (DIP), scaled by the window DPI (PerMonitorV2).
  5. The taskbar icon (Form.Icon) is NOT part of this work: do not change it nor implement blinking for it.
  6. Leave room and a hook for a "?" (help) button, without implementing any help behavior.
- Language of code and comments: American English. UI text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE creating or changing files)

=== Discovery: title bar ===
SkillMonitor.Controls (csproj, TargetFramework, namespaces, controls folder) : FOUND (paths)
ColorTabControl and ColorTabStyle (style API pattern and theme application pattern) : FOUND (paths)
P/Invoke pattern already used in the repository (LibraryImport/DllImport, AllowUnsafeBlocks, an existing NativeMethods class?) : FOUND (paths)
Skill Monitor MainForm (read-only: how the window is built, docked controls, FormClosing/hiding to the tray) : FOUND (path)
Test project : FOUND (path)
===================================
If SkillMonitor.Controls does not exist, stop and report.


SCOPE

PART A - STYLE

A1. TitleBarStyle type (immutable record, same style as ColorTabStyle): Back, Fore (text and icons), ForeInactive (window without focus), ButtonHoverBack, ButtonPressedBack, CloseHoverBack, CloseHoverFore, Border (1 px line at the bottom of the bar).
A2. Static presets:
   - TitleBarStyle.FromSystemColors(): Windows light theme. Back = SystemColors.Control, Fore = SystemColors.ControlText, ForeInactive = SystemColors.GrayText, Border = SystemColors.ControlDark, hover and pressed derived from SystemColors.Control (slightly darker; compute, no fixed color). CloseHoverBack = Windows 11 close red (#C42B1C) with white CloseHoverFore: the only fixed color allowed, documented.
   - TitleBarStyle.Dark: black background slightly different from the window body black (#101012), white Fore, light gray ForeInactive, derived hover/pressed, subtle Border, CloseHover equal to the light one.
   The host (UI 9) decides which one to use and can supply its own style.
A3. Contrast: Fore over Back, ForeInactive over Back, and CloseHoverFore over CloseHoverBack >= 4.5:1 in both presets (test).

PART B - GENERIC ICON SOURCE

B1. Interface IIconSource { Image GetImage(int pixelSize); event EventHandler Changed; }. The caller of the image owns it and disposes it (document this). Implementation StaticIconSource(Icon) that returns the image at the requested size (sharp, without stretching a 16x16 when a larger size exists in the Icon).
B2. The bar draws the icon at 24 DIP scaled by the DPI, asking GetImage(pixelSize). When Changed fires (on any thread), the bar marshals to the UI thread, coalesces consecutive firings, and redraws, disposing the previous image correctly (no GDI handle leaks). Without an icon source: no icon, and the title stays centered.

PART C - TitleBar CONTROL (GDI+)

C1. Height 48 DIP; buttons of 56 x 48 DIP (constants in a single place), aligned right: [Help optional] [Minimize] [Maximize/Restore] [Close]. Icon on the left with a 16 DIP margin.
C2. Title centered on the TOTAL width of the window: reserve the same space on both sides (the larger of the left group and the right group, plus margin) so the text does not collide; ellipsis at the end when it does not fit. Follows Form.Text in real time. Default font Segoe UI 10 pt (TitleFont property).
C3. Buttons: glyphs drawn in GDI+ (no icon-font dependency), thin strokes in the Windows 11 style, scaled by DPI; Maximize alternates with Restore according to the window state. Hover and pressed with ButtonHoverBack/ButtonPressedBack; Close with CloseHoverBack/CloseHoverFore.
C4. Window without focus: title and glyphs in ForeInactive.
C5. 1 px line at the bottom with Border. Double buffering, anti-aliasing, flicker-free redraw.
C6. Pure public method HitTest(Point clientPoint) -> TitleBarHit { None, Caption, Icon, Minimize, Maximize, Close, Help } based on the geometry (testable without a window).
C7. Accessibility: AccessibleRole TitleBar, AccessibleName = title; child accessible objects for Minimize, Maximize/Restore, Close, and Help with name and DoDefaultAction. Tooltips "Minimize", "Maximize" / "Restore", "Close", "Help".
C8. Room for the "?" (Help): property ShowHelpButton (default false), event HelpClicked, and property HelpToolTip (default "Help"). When on, draw a "?" button of the same size as the others, immediately to the left of Minimize, with the same hover/pressed states, and the title stays centered (the reserved-space calculation accounts for the button). No behavior beyond raising the event. Do not complicate beyond that.

PART D - BASE FORM ChromeForm : Form

D1. Usage: the app swaps ": Form" for ": ChromeForm" and sets the style (property TitleBarStyle) and the icon source (property TitleBarIconSource). Designer not required.
D2. The bar is created and hosted by the form itself (Dock = Top). Ensure the correct docking order: the bar must be processed before the other docked controls (e.g. SendToBack or equivalent), so that a Dock = Fill control and a Dock = Bottom control already in the form stay below it and are not overlapped. Test the order rule.
D3. Windows messages (WndProc):
   - WM_NCCALCSIZE: remove the visual title bar preserving the native resize frame; with the window MAXIMIZED, reduce the client area by the frame thickness (so it does not spill outside the monitor) and, with the taskbar in auto-hide, leave 1-2 px on the edge where the taskbar is (otherwise it will not reappear).
   - Extend the frame into the client area (DwmExtendFrameIntoClientArea with minimal margins) to keep the native SHADOW.
   - WM_NCHITTEST (coordinates): classify using OUTER-window-local points for resize edges/corners, and TITLE-BAR-local points (ScreenToClient of the form, then subtract the TitleBar control Bounds) for caption/icon/buttons. Do not pass raw screen or outer-window points into TitleBar.HitTest.
   - WM_NCHITTEST (regions): HTMINBUTTON, HTMAXBUTTON, and HTCLOSE over those buttons (HTMAXBUTTON is mandatory for the Windows 11 Snap Layouts flyout); Help ("?") is HTCLIENT. Caption and Icon MUST return HTCLIENT (not HTCAPTION / HTSYSMENU): returning HTCAPTION over a child TitleBar control is unreliable in WinForms and leaves the window unable to drag. The TitleBar itself starts a native caption drag (see D3b). Resize edges and corners (HTLEFT, HTRIGHT, HTTOP, HTBOTTOM, and diagonals) with the frame thickness from GetSystemMetricsForDpi (SM_CXSIZEFRAME + SM_CXPADDEDBORDER), corners with priority, resize disabled when maximized.
   - Caption buttons win over resize: when the pointer is inside the title bar and HitTest is Icon / Minimize / Maximize / Close / Help, return that region BEFORE applying the top/right frame-thickness resize hit. Otherwise the top-right strip steals Min/Max/Close.
   - Button states during hover/pressed: WM_NCMOUSEMOVE, WM_NCMOUSELEAVE, WM_NCLBUTTONDOWN, WM_NCLBUTTONUP for Min/Max/Close. On NC mouse-move, resolve the button with title-bar-local coordinates (same as NCHITTEST). On NCLBUTTONDOWN for Min/Max/Close: update pressed state and do NOT call DefWindowProc (Win11 snap / system caption would swallow the click). On NCLBUTTONUP for the same button: apply Minimize / Maximize-or-Restore / Close yourself (WindowState / Close), then do not DefWindowProc. Ensure the "pressed" state does not get stuck when the pointer leaves or releases outside the button. Also accept CaptionButtonActivated from the TitleBar client path as a fallback that calls the same apply method.
   - Right click on the bar or the icon opens the system menu; Alt+Space keeps working; Alt+F4 and the Close button go through FormClosing normally (the app may cancel/hide to the tray).
   - WM_GETMINMAXINFO: maximize respecting the work area of the current monitor (taskbar visible or not) and the form's MinimumSize/MaximumSize.
   - WM_DPICHANGED and WM_SETTINGCHANGE: recalculate height, buttons, frame thickness, and fonts.
   - WM_ACTIVATE / focus: update the bar's active/inactive state.
D3b. Caption drag and double-click (client path on TitleBar — required because Caption/Icon are HTCLIENT):
   - Left mouse down on Caption or Icon: arm a drag; do not start moving yet.
   - Mouse move with button down past a small threshold (about 4 px): ReleaseCapture + SendMessage(owner.Handle, WM_NCLBUTTONDOWN, HTCAPTION, 0) so Windows performs the real caption drag (Aero Snap, drag-while-maximized restore, Win+Arrows still work as usual after the drag starts).
   - Mouse up or leave: disarm without dragging (so a plain click does not steal focus into a no-op move).
   - Double-click on Caption or Icon: toggle Maximized / Normal on the owner form (do not start a drag on the second click's down).
   - Expose a small public helper (e.g. TitleBar.BeginCaptionDrag(Form)) that wraps ReleaseCapture + SendMessage for tests and reuse.
D4. Windows 11: set DWMWA_WINDOW_CORNER_PREFERENCE = rounded and, when available, DWMWA_BORDER_COLOR consistent with the style (or the system default); any failure is silently ignored.
D5. Safety switch: property UseCustomChrome (default true), to be set by the host BEFORE the handle is created. With false: the bar is not created, no WM_NCCALCSIZE/WM_NCHITTEST handling is done, and the form behaves like a plain native Form (with the native title).
D6. No leaks: dispose the bar, images, and fonts when closing; do not subscribe to static events without removing the subscription.


RESTRICTIONS

- Do not change the Skill Monitor app or any other project.
- Do not refactor ColorTabControl beyond what is necessary (ideally nothing).
- No hard-coded paths. No new packages. Do not refactor beyond what is necessary.
- Tests (in the existing `Tests\SkillMonitor.Tests`; pure logic only, no real window):
  1. Bar geometry for several widths and DPI 96/120/144/192, with and without the Help button: rectangles of the icon, buttons, and drag area; symmetric title area (reserved space equal on both sides) and centered; ellipsis when it does not fit.
  2. Bar HitTest: each region; a point outside; the drag area excludes buttons and icon.
  3. Form hit-test classification: corners with priority over edges, edges, bar, client; resize disabled when maximized; thickness scaled by DPI. Caption buttons win over the top-right resize edge. ToHt maps Caption and Icon to HTCLIENT; Minimize/Maximize/Close to HTMIN/HTMAX/HTCLOSE.
  4. Button state machine: hover, pressed, left, released outside the button (does not trigger), state does not get stuck; hit-test code -> button mapping.
  5. Maximized client-area calculation (frame insets and the auto-hide taskbar rule on each edge) using simulated inputs.
  6. Style presets: contrast >= 4.5:1; FromSystemColors uses SystemColors; derived hover/pressed differ from the background.
  7. IIconSource: coalesce several Changed into a single update; disposal of the previous image (Dispose counter with a fake source); no source = no icon.
  8. Title: sync with Form.Text (formatting and ellipsis logic).
  9. Docking order: with a Dock = Fill panel and a Dock = Bottom panel added before the bar, the resulting layout leaves the bar at the top without overlap (in-memory control layout test, without showing the window).
  Each test must fail if the logic is inverted. The GDI+ drawing and the WndProc themselves are not tested automatically.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output of SkillMonitor.Controls and the full dotnet test output (absolute paths): 0 errors, 0 new warnings, tests green.
4. Confirmation that no file of the app was changed (git status limited to the app paths).
5. Table of the Win32 calls used (function, constant, reason).
6. Visual validation checklist for the maintainer (to be run after UI prompt 9): press and drag on the title text (window must move); double-click the title to maximize/restore; Min/Max/Close clicks must work (not stolen by resize); drag to the edges and Win+Arrows; hover the maximize button and see the Snap Layouts flyout if HTMAXBUTTON is still used for hover; maximize with the taskbar visible and in auto-hide; maximize on two monitors; drag the window between monitors with different DPI; drag the maximized window to restore; Alt+Space; right click on the bar; Alt+F4; resize by all edges and corners; minimize and restore animation; light and dark themes; window without focus.
7. Notes for the maintainer (known limitations). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Only SkillMonitor.Controls and the tests changed; the app untouched
- [ ] No FormBorderStyle.None; native frame, shadow, snap, and animations preserved
- [ ] HTMAXBUTTON for Min/Max NC path; Caption/Icon are HTCLIENT; TitleBar client drag moves the form
- [ ] Caption buttons win over top-right resize; NCLBUTTONDOWN for Min/Max/Close does not DefWindowProc
- [ ] NC button states do not get stuck; ApplyCaptionButton on NC up and on CaptionButtonActivated
- [ ] Maximized respects the work area and the auto-hide taskbar
- [ ] 48 DIP and 56x48 DIP buttons scaled by DPI (PerMonitorV2); WM_DPICHANGED handled
- [ ] Title centered on the whole window, with ellipsis
- [ ] Presets: light = SystemColors; dark = slightly different black, white text and icons; contrast >= 4.5:1
- [ ] IIconSource with coalescing and leak-free disposal
- [ ] "?" slot (ShowHelpButton, HelpClicked, HelpToolTip) with no behavior, off by default
- [ ] UseCustomChrome = false returns to the native Form
- [ ] Accessibility and button tooltips
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
