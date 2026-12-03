FEATURE PROMPT 12 - Skill Monitor: inventory supporting .md files inside "skills" folders

Run order: 23 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push.
- Do NOT run the application (no dotnet run). Only build and tests.
- Do NOT change anything in the UI beyond what this prompt asks (only ONE new line in the Info tab, described below).
- Do NOT install new NuGet packages.
- Do NOT delete or move any file on disk.
- If MSB3026 / MSB3027 (locked file) appears, only report it. Do NOT kill processes.
- Comments and identifiers in American English; user-facing text in American English.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, SQLite). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Already executed: Initial 1-2, the Info tab (UI 3), and Feature 10 (ignored roots). The Downloads prompts (Features 7-8) are optional; if present, they must not be affected.
- Today the monitor inventories only SKILL.md files (plus files inside ".skills" folders). Skill folders also contain OTHER .md files that the agent reads (supporting documents, indexes, references). The rule is GENERIC: it applies to any .md in any folder named "skills", without depending on a file name, a platform, or a tool. A real example, only ONE case and not a special case:
  `C:\work\project\.tool\skills\Reference\Apis\api-agenda.md` and `...\api-index.md` (20 files, all rewritten in the same minute on every generation).
  These files influence the agent exactly like a SKILL.md (including the risk of malicious instructions), but today the monitor does not see them.

Goal: a new scope rule. A .md file that is NOT named SKILL.md and lives inside a skills folder is inventoried as "support" (Kind = Support), with the same status lifecycle, Risk, Edit, and Diff as the other items.

- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

1. Locate SkillMonitor.csproj and the test project (absolute paths).
2. Locate where the scanner, the watcher, and the reconciliation decide that a file is a skill (the scope rules, FileSystemScanner, and related code). Print file and method.
3. Locate how the monitor detects change (SHA-256 hash vs modified date). Confirm whether rewriting the SAME content produces status Changed or not.
4. Locate where the Info tab totals are computed (Skill folders, Estimated tokens, Size, Newest/Oldest, Skills (SKILL.md), pie by month) and the Time-line.
5. Locate the idempotent SQLite migrations (SkillItem table) and how new columns were added before.
6. Locate Rename and Archive handling in the grid menu, the ignored roots (Feature 10), and the reparse-point skip: the new rule must NOT bypass them.
7. Locate the Downloads isolation (SkillItem.Source = 'Downloads'), if present: it must NOT be affected.
If a mandatory item is MISSING, stop and report before changing anything.


SCOPE

1. Generic "skills folder" rule: a file is a support file when (a) the extension is .md (case-insensitive) and (b) the name is different from SKILL.md and (c) ANY ancestor of the path, at any depth, has the exact name "skills" (case-insensitive). Nothing else. Do not depend on a file-name prefix, a platform name, a tool folder (.cursor, .claude, .vscode, etc.), or the existence of a SKILL.md in the folder. No complex regex; keep the rule in a single testable class (for example SkillSupportFileRule).
2. The rule respects ALL existing exclusions: excluded folders (node_modules etc.), the ignored roots of Feature 10, reparse points, and the Downloads isolation. If the new rule bypasses any of them, that is a defect.
3. Database: idempotent migration adding SkillItem.Kind (TEXT NOT NULL DEFAULT 'Skill'); values 'Skill' and 'Support'. Existing items stay 'Skill'. No column removed.
4. Baseline without flooding the screen: on the first scan after the migration, the support files that already exist enter with status Seen (record a "baseline" event), WITHOUT becoming New. Control it with a Settings key (for example SupportBaselineDone) so it runs only once. After the baseline, a new support file = New, different content = Changed, like any item.
5. Change by content only: if Discovery shows that detection uses the modified date, a file rewritten with the SAME content (like the 20 api-*.md files regenerated together) must NOT become Changed. Compare SHA-256 before changing the status. If it already works that way, just cover it with a test.
6. Same features as SKILL.md for Support items: Edit, Diff, Risk (same cache by SHA-256), Mark item as seen, Open this folder, Rename (renames only the FILE, never the folder), and Archive (same current rule).
7. Totals and charts: the existing numbers (Skill folders, Estimated tokens, Size, Newest/Oldest, Skills (SKILL.md), the pie by month, the Time-line) count ONLY Kind = 'Skill', to keep their current meaning. Add ONE new row in the Info tab, below "Skills (SKILL.md)": "Support .md files" with the count and, beside it, the token estimate (chars/4) of those files only. No other visual change. (A later prompt turns this into a matrix.)
8. The token statistics (CharCount/TokenEst columns) also apply to Support items, with the same on-demand fill.


RESTRICTIONS

- Do not include other file types (.mdc, .txt, .json): only .md.
- Do not inventory .md files outside folders named "skills" by this rule (a loose README in a project does not enter).
- No specific file name, folder, platform, or tool name may be hard-coded in the rule.
- Do not change the Downloads tab, the .md.off quarantine, or the sound alert.
- Do not create a settings screen or a new column in the grids (the file name already distinguishes SKILL.md from the others).
- Do not refactor beyond what is necessary.


DELIVERABLE

1. Discovery report (FOUND/MISSING with paths).
2. List of created and changed files and a summarized diff.
3. Clean build with the absolute path of the csproj: 0 errors, no new warnings.
4. dotnet test result with counts.
5. Notes for the maintainer (risks, decisions, questions). Wait for approval before committing.


MANDATORY TESTS (in `Tests\SkillMonitor.Tests`; each must FAIL if the logic is inverted)

- Rule (use generic names in the tests): X\skills\a.md is Support; X\skills\a\b\c\d.md (depth 4) is Support; X\Skills\a.md (uppercase) is Support; SKILL.md stays Skill; X\docs\a.md, X\skillset\a.md, and X\myskills\a.md are NOT inventoried (the folder name must be exactly "skills"); a .md in a folder that contains SKILL.md but has no "skills" ancestor is NOT inventoried; an uppercase .MD extension works; .mdc and .txt do not enter.
- Exclusions: a support .md inside an ignored root (Feature 10), an excluded folder, a reparse point, or Downloads does NOT enter.
- Migration: idempotent (running twice neither fails nor duplicates); old items stay Kind = 'Skill'.
- Baseline: the first scan inserts existing support files as Seen and does NOT generate New; a second scan with a new support file generates New; the Settings key prevents repeating the baseline.
- Change: rewriting the same content does NOT generate Changed; different content generates Changed.
- Totals: Skills and the pie ignore Support; the new row counts only Support.
- Every positive case must have an equivalent negative case; a test that passes with any input is wrong.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Generic rule: any .md under any folder named "skills", no hard-coded name
- [ ] No file on disk deleted or moved
- [ ] Downloads tab and Feature 10 (ignored roots) intact
- [ ] Only visual change: the "Support .md files" row in the Info tab
- [ ] Baseline does not flood "Check new items"
- [ ] Rewriting identical content does not generate Changed
- [ ] Build 0 errors and tests green (or a failure with a known reason, reported)
- [ ] No new NuGet package, no commit/push/deploy, app not run
