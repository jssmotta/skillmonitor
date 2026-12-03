FEATURE PROMPT 2 - Skill Monitor: token estimates in the inventory (CharCount / TokenEst) with background backfill

Run order: 5 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer.
- Do NOT change the behavior of any existing UI. This prompt only stores data; nothing new is shown yet.
- Do NOT install new NuGet packages.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Source in `src\SkillMonitor`, tests in `Tests\SkillMonitor.Tests`.
- Earlier prompts already executed: Initial 1 and 2, Feature 1 (AI risk), UI 1 (Tree Skills). Later prompts (Info tab, Est. Tokens grid column) consume the data created here.
- Language of code and comments: American English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: token estimates ===
csproj and test project : FOUND (paths)
Current schema of the item table (columns) and where it is created/migrated : FOUND (path)
Where the scanner computes size and SHA-256 of each file : FOUND (path)
Where text file reading lives (2 MB limit, encoding) : FOUND (path)
Save/change flow (editor save, watcher change) that updates hash and size : FOUND (paths)
Settings table/methods : FOUND (path)
Event that signals inventory changes : FOUND (path)
===================================
If the csproj or the item table is MISSING, stop and report.


SCOPE

1. Add to the item table the columns CharCount (INTEGER NULL) and TokenEst (INTEGER NULL), by idempotent migration (check PRAGMA table_info before ALTER TABLE; never recreate the table; never lose data).
2. Token estimate = ceil(CharCount / 4), where CharCount is the number of characters of the decoded text. Binary file or file above 2 MB: CharCount = 0 and TokenEst = 0. (NULL means "not computed yet".)
3. The scanner and the save/change flow now fill CharCount and TokenEst when reading the file (reuse the read that already computes the SHA-256, without reading the file twice when possible).
4. Backfill: at startup, rows with TokenEst NULL are filled in the background, in batches, at low priority, without freezing the UI and WITHOUT generating New/Changed events, WITHOUT changing Status, and WITHOUT touching dates. A file that disappeared from disk during the backfill is ignored without error.
5. After each batch is written, raise a lightweight "tokens written" event (carrying the affected item ids) so that a grid can refresh only the affected rows. Do not use the general inventory-change event for this (it would reload everything).
6. Put the estimate rule in one pure static method (for example TokenEstimator.FromCharCount(int)) used everywhere. Do not create a second counting mechanism.


RESTRICTIONS

- Do not change the scanner, watcher, archiving, editor, or diff beyond what is needed to fill the two columns.
- Do not change any UI. Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`, temporary SQLite database): the ceil(chars/4) rule (0, 1, 4, 5, 8 characters); idempotent migration (running twice changes nothing and keeps data); backfill fills only NULL rows, generates no events, does not change Status or dates, ignores a missing file without error, and processes in batches; the "tokens written" event carries exactly the affected ids. Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report.
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path): 0 errors and 0 new warnings. Output of dotnet test.
4. Notes for the maintainer. Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change
- [ ] Idempotent migration of CharCount/TokenEst
- [ ] ceil(chars/4) in a single place; binary or above 2 MB = 0
- [ ] Scanner and save flow fill the columns without reading twice
- [ ] Backfill in the background, in batches, no events, no Status or date changes
- [ ] "Tokens written" event after each batch
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
