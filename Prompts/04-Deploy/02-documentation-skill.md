DEPLOY PROMPT 2 - Skill Monitor: create the "skill-monitor" documentation skill (pre-release documentation from the code)

Run order: 21 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- This prompt does NOT change source code. It only READS the Skill Monitor code and CREATES one SKILL.md file.
- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the file for the maintainer to approve.
- Do NOT run the application (no dotnet run).
- Do NOT write into the skill any secret, environment variable value, API key, or user-specific path other than the ones the code itself defines as defaults. The OPENAI_API_KEY and SKILLMONITOR_NOTIFY_SECRET variables appear only by NAME.
- Do NOT invent. Every statement in the skill (class, method, table, column, Settings key, path, folder pattern, constant) must have been confirmed by reading the code. What is not confirmed does not go in the skill.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Source in `src\SkillMonitor`, library in `src\SkillMonitor.Controls`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- The prompts in Initial, Features, and UI were executed: monitoring and inventory, tabs (Check new items, Downloads, Items by Folder, Search, Tree Skills, Time-line, Info), the Edit | Diff | Risk view with AI analysis, the Est. Tokens column, the grid context menu (Rename, Archive/Restore, Open this folder..., Restore from quarantine), Downloads quarantine and email alerts, dark mode, colored tabs, and the custom title bar. Document only what the code really contains: if something was not applied, it does not appear.
- Destination: the repository's Cursor skills folder, in a new folder called skill-monitor, file SKILL.md: `.cursor\skills\skill-monitor\SKILL.md`. Discovery locates the existing skills folder (if the repository has none, create `.cursor\skills\`).
- Language of the skill text: American English. Identifiers, classes, and paths stay as in the code.
- Mode: autonomous agent, end to end. Maximum 3 verification-and-fix cycles; if something cannot be confirmed, report it instead of guessing.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE creating the file)

Read the relevant code completely before writing. Report in this format:
=== Discovery: skill-monitor documentation ===
App csproj and test project csproj : FOUND (paths)
Cursor skills folder in the repository : FOUND (path) | DOES NOT EXIST
Existing skill about Skill Monitor? : YES (path) | NO - if YES, stop and report (the task becomes a review, not a creation)
Entry point (Program/Main, single instance, tray) : FOUND (path)
Scanner and watcher (folder patterns, extensions, drives, debounce) : FOUND (paths)
SQLite layer (database file, tables, columns, migrations, PRAGMAs) : FOUND (paths)
UI controls (MainForm, SkillTabsControl, SkillSplitView, SkillGridControl, SkillDetailControl, Editor, Diff, Risk, Info, Tree, Time-line, Downloads, StatusBar, PieChart, TimelineChart) : FOUND (paths)
Risk analysis (SecretRedactor, SkillRiskAnalyzer, key provider, PromptVersion, cache) : FOUND (paths)
Tokens (CharCount/TokenEst, backfill) : FOUND (paths)
Downloads (monitor, keyword scanner, quarantine, alert service, email queue) : FOUND (paths) | NOT PRESENT
Theme (ThemeManager, Settings key) : FOUND (path)
Library (SkillMonitor.Controls: ColorTabControl, ChromeForm, TitleBar) : FOUND (paths) | NOT PRESENT
Archive/restore/rename/open folder : FOUND (paths)
Install scripts : FOUND (paths) | NOT PRESENT
External integrations (Windows Run key, notification relay, OpenAI) : FOUND | DOES NOT EXIST
Tests (count and what they cover) : FOUND (paths)
===================================
If the app csproj is MISSING, stop and report.


SCOPE

1. Create the file `.cursor\skills\skill-monitor\SKILL.md` with frontmatter:
   - name: skill-monitor
   - description: in English, saying WHAT it is and WHEN to load it. It must contain the real triggers: "Skill Monitor", "SkillMonitor", "skill monitor", SKILL.md, skills inventory, .mdoff, Disabled folder, Tree Skills, skill risk analysis, Est. Tokens, Downloads quarantine, tray icon of Skill Monitor. State that it is for writing agent prompts, debugging, or extending the app. No angle brackets (< >) in the frontmatter.

2. Body of the skill, in this order (omit a section only if the code really does not have the subject):
   a. What Skill Monitor is and what it is for (3 to 5 lines). Where the code lives (path relative to the repository), TargetFramework, the test project, and how to build/test (dotnet commands with the csproj path). Record that visual validation always belongs to the maintainer (do not use dotnet run in prompts).
   b. How the app works at runtime: single instance, tray (icon, blinks with pending items, toast), the form never opens by itself, tray menu, start with Windows (if it exists).
   c. Monitoring and inventory: what is monitored (folder and file patterns), drives, initial scan, watcher, debounce, the states New / Changed / Seen / Archived / Missing and the transition rules, reparse point protection, self-write (how the app ignores its own changes).
   d. SQLite database: default database and data folder path, tables and relevant columns (items, versions, Events, Settings, RiskAnalyses, others), known Settings keys, how migrations are done (idempotent), and PRAGMAs used.
   e. Interface: map of the controls (each UserControl and its responsibility), the tabs in the real order, grid columns, default sorting of each tab, context menu, detail panel (Edit | Diff | Risk), status bar.
   f. Semantics of Archive / Restore / Rename: where the file goes and with which extension (.mdoff, Disabled folder), what Rename renames (skill folder vs file; SKILL.md is never renamed) and what it does NOT change (content/frontmatter), how the inventory is updated.
   g. AI risk analysis: provider and default model, environment variable (name only), where the key is read (and that it is never stored), secret redaction before sending, limits (size, truncation), result format, cache by Sha256 + model + PromptVersion, the "click only" rule, and how to change the prompt (increment PromptVersion).
   h. Tokens: formula (chars/4, ceil), where it is computed, background backfill, meaning of "...", "-", and a number in the Est. Tokens column, relation to the Info tab total.
   i. Info tab, Time-line, and Dark mode: definitions of the totals (what a skill is, what a skill folder is, active items only), the pie chart, the timeline granularities, ThemeManager, the persistence key, and the rule that new controls use theme tokens and never fixed colors.
   j. Downloads (only if present): the separate scope (Source), the keyword scanner and the editable keywords file, quarantine (.md.off vs .mdoff), alert sound rules, and the optional email relay (variable names only).
   k. Invariants and pitfalls (short list, only those confirmed in the code or in the prompt decisions): e.g. never read files on the UI thread; the grid never computes tokens; analysis never automatic; a folder rename needs self-write first; the light theme is the default and must not change its appearance.
   l. How to extend (short recipes): add a grid column, add a tab, add a risk category or change the AI prompt, add a context menu item, add a Settings key, add a schema migration.
   m. How to request changes from the coding agent about this app: one prompt, one responsibility; ask for Discovery first; no commit, no deploy, no dotnet run. Refer to the `Prompts\` folder of the repository for examples.
   n. History: a short table with date and what changed, per prompt applied. Dates only when they can be confirmed (git log, read-only); otherwise omit the date column values and list the prompts in order.
   o. Known limitations (for example dark theme limits in WinForms, MessageBox not themeable, the calendar drop-down) only if confirmed.

3. Size and style: at most 400 lines. Objective text, tables where they help, short code blocks. Do not repeat long code excerpts: cite file and method.

4. Mandatory verification before finishing: for EACH class name, method, table, column, Settings key, constant, and path cited in the skill, confirm with a code search (grep / Select-String) and record it in the verification table of the Deliverable (item, where it was found). Remove from the skill any item that is not confirmed. Also validate that the frontmatter is well formed (--- delimiters, name and description present, valid YAML).


RESTRICTIONS

- Do not change any file other than the new SKILL.md. No other skill, rule, or code is edited. If you think another document should mention Skill Monitor, only SUGGEST it in the Deliverable.
- Do not copy content from the prompts; describe what the CODE does today. If the code diverges from what the prompts asked for, the skill documents the code and the divergence goes into the Deliverable.
- No secrets, no environment variable values, no personal data.


DELIVERABLE

1. Discovery report.
2. The full path of the created SKILL.md and its line count.
3. Verification table (cited item -> file/method where it was confirmed).
4. List of divergences between what the prompts asked and what the code does (if any) and of items that could not be confirmed and were left out.
5. Suggestions (not applied) of other documents that should mention Skill Monitor.
6. Wait for the maintainer's approval before committing.


CHECKLIST

- [ ] Discovery printed before creating the file; no duplicated skill
- [ ] Only one file created: skill-monitor\SKILL.md; no code changed
- [ ] Frontmatter with real triggers in the description
- [ ] All sections based on code that was read; verification table complete
- [ ] No secret, environment value, or personal data
- [ ] At most 400 lines
- [ ] No commit, no push, no deploy, app not run
