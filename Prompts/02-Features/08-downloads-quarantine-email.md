FEATURE PROMPT 8 - Skill Monitor: Downloads - automatic quarantine (.md.off) + email alert for Strong findings

Run order: 14 (see Prompts/README.md)

ABSOLUTE RULES (read before any action)

- Do NOT deploy, do NOT publish anything, do NOT commit, and do NOT push. Leave the diff for the maintainer to review.
- Do NOT run the application (no dotnet run and no visual validation). Visual validation belongs to the maintainer. No test may touch the real Downloads folder, the network, a real relay endpoint, real email, or a real sound.
- Email goes ONLY through an HTTPS notification relay endpoint configured by the user (see RELAY CONTRACT). FORBIDDEN: SMTP, MailKit, System.Net.Mail, or any direct email sending.
- The relay secret (SKILLMONITOR_NOTIFY_SECRET) never goes in code, never in SQLite, never in a log, exception, screen, or email. It is read only from an environment variable.
- Quarantine is ONLY a rename (append ".off" to the name). Do NOT delete, do NOT move to another folder, do NOT change the file content.
- Downloads content is third-party and untrusted: everything that comes from it and goes into the email (name, excerpt) is treated as hostile text (see Part C).
- Do NOT install new NuGet packages. Do NOT change the behavior of anything in the UI beyond what this prompt describes.
- If the build fails because of a locked file (MSB3026 / MSB3027), report it in the Deliverable. Do not try to kill processes.


CONTEXT

- App: Skill Monitor (Windows Forms .NET, tray, SQLite inventory). Projects: `src\SkillMonitor\SkillMonitor.csproj`, tests in `Tests\SkillMonitor.Tests`. Confirm in Discovery.
- Feature prompt 7 was already executed (Downloads tab, DownloadsMonitor, DownloadsKeywordScanner, DownloadsAlertService, audio button, Source = 'Downloads', FlagTier/FlagSha256). If those do not exist, stop and report.
- This prompt ADDS to Feature 7: when a .md file in Downloads has a STRONG finding, the app (1) renames the file to <name>.md.off, (2) sends an alert email, and (3) also shows the .md.off files in the Downloads tab.
- Do not confuse: ".md.off" (quarantine in place, inside Downloads) and ".mdoff" (archive to the Disabled folder, already existing). They are different mechanisms; do not unify them.
- Language of code and comments: American English. UI text: English. Email text: English.
- Mode: autonomous agent, end to end. Maximum 3 build-and-fix cycles; if the build still fails, deliver the gap report.


MANDATORY REFERENCE - DISCOVERY (print the report BEFORE changing any file)

=== Discovery: Downloads quarantine + email ===
DownloadsMonitor (watcher filter, extension predicate, initial scan, reconciliation) : FOUND (path)
DownloadsKeywordScanner, FlagTier/FlagSha256/FlagRulesVersion and where the result is stored : FOUND (paths)
DownloadsAlertService (monitored set, sound, mute, re-arm) and the calculation of "Downloads (N)" and of the tray blinking : FOUND (paths)
RenameService / SelfWriteRegistry / path update in the inventory in a transaction / editor continuity : FOUND (paths) - will be reused
Events table, SqliteSchemaMigrator, and SqliteSettingsProvider : FOUND (paths)
Environment-variable key reader (Process/User/Machine, used by the AI risk feature) : FOUND (path)
SecretRedactor : FOUND (path)
Existing HttpClient usage and conventions : FOUND (paths)
Grid context menu and the rule "Archive only for an active .md" : FOUND (path)
Test project : FOUND (path)
===================================
If DownloadsMonitor or DownloadsAlertService is MISSING, stop and report.


RELAY CONTRACT

Email is delivered by a notification relay that the user hosts (for example a small serverless function that forwards to an email provider). The app only speaks plain HTTPS JSON to it.

- POST JSON to the relay URL, header X-Auth-Token with the value of the SKILLMONITOR_NOTIFY_SECRET environment variable, Content-Type application/json. Expected answers: 200 = accepted; 401 = wrong secret; 400 = invalid JSON; anything else = failure.
- Payload fields: event ("DownloadsAlert"), success (bool; false for an alert), system ("SkillMonitor"), date (yyyyMMdd), subject (the exact email subject), message (PLAIN one-line text, never HTML), details (lines in the format "[STATUS] [context] text").
- The relay URL comes from the setting NotifyWebhookUrl (no default value; the user sets it). The secret comes ONLY from the environment variable SKILLMONITOR_NOTIFY_SECRET (order Process, User, Machine).
- A notification failure never brings the app down.


SCOPE

PART A - AUTOMATIC QUARANTINE

A1. The monitor now considers two file types in Downloads: ".md" and ".md.off" (end of the name, case-insensitive). Adjust the FileSystemWatcher filter (use a broad filter and decide in code through a single predicate IsDownloadsTarget) and the scan/reconciliation. Do not match ".mdx", ".md.off.tmp", ".md.off.bak", or partial download files.
A2. "Is quarantined" is DERIVED from the name: IsQuarantined = path ends with ".md.off". No new column for that. .md.off files that already exist in Downloads (made by you, by earlier versions, or by any other cause) appear as quarantined.
A3. New columns in SkillItem (idempotent migration): ApprovedSha256 (TEXT NULL), NotifiedKey (TEXT NULL; format "<normalized path>|<sha256>"), QuarantineError (TEXT NULL; last failure reason).
A4. Rule: when the scan of a Downloads .md item finishes with FlagTier = Strong, and FlagSha256 differs from ApprovedSha256, and the setting DownloadsAutoQuarantine = true (default true), the app renames it to <full name>.off (example: report.md -> report.md.off; A.MD -> A.MD.off; preserve the case).
   - Collision: if the destination exists, use "<name without extension> (2).md.off", then (3), and so on.
   - Reuse the RenameService infrastructure: register self-write BEFORE, rename in the same directory, update the inventory in a SQLite transaction (rollback consistent with disk), keep Status, dates, versions, and risk analyses, keep the editor/detail panel pointing to the new path without losing unsaved text.
   - File in use/locked: up to 5 attempts 3 s apart; if it keeps failing, store QuarantineError and try again at every reconciliation; the item stays "not neutralized" (see Part B). A failure message never brings the monitor down.
   - Also applies to the first scan (a dangerous file that was already there).
   - .md.off files are NEVER renamed again. They keep being scanned for keywords (to display the findings), but never trigger a new quarantine.
A5. An Events record for each action: Quarantined, QuarantineFailed, QuarantineRestored, QuarantineSuppressed. No file content.
A6. Restore from quarantine (user action)
   - New context menu item, only for .md.off items: "Restore from quarantine". (For these items, "Rename" is disabled and "Archive" follows the existing rule of only applying to an active .md.)
   - If the item has FlagTier = Strong: ask for confirmation ("This file has STRONG findings. Restore it anyway?", Yes/No with No as the default).
   - On confirm: store ApprovedSha256 = FlagSha256 BEFORE renaming (so the monitor does not quarantine again), self-write, rename removing the final ".off". If the name without .off already exists, do not overwrite: clear message and nothing changed. QuarantineRestored event.
   - The approval is valid only for that content: if the hash changed, the normal rule applies again.
   - Restore done OUTSIDE the app (rename in Explorer): the monitor sees a Strong, unapproved .md and quarantines it again, silently (no new email because NotifiedKey already exists, no sound), recording QuarantineSuppressed. Document this in the notes.

PART B - DOWNLOADS TAB: DISPLAY AND ALERT

B1. .md.off files always appear in the Downloads tab (they do not depend on "Show archived"), with the Status column showing "Quarantined" (keeping bold while the item has not been seen). The Flag column keeps showing STRONG/weak/- normally; an approved Strong item shows "STRONG (approved)".
B2. Definitions (replace those of Feature 7 where they conflict):
   - NeedsAttention(item) = Strong AND not approved AND (not quarantined OR not yet seen, i.e. Status New/Changed). Selecting the item marks it as seen, as today.
   - "Downloads (N)" in the tab title, the red tab color, and the tray blinking use NeedsAttention.
   - Sound REPEAT set (every 5 min) = Strong AND not approved AND not quarantined (i.e. not neutralized: rename failure or DownloadsAutoQuarantine turned off).
   - Immediate sound: still plays once when a new Strong appears (including when it is quarantined right after). Audio button, mute, and re-arm continue as in Feature 7, using these sets. A silent re-quarantine (A6) does not play a sound.
B2b. Existing toast: text "N strong findings in Downloads (X quarantined)"; clicking opens the form on the Downloads tab.
B3. Warning strip of the tab (the same one used for the keyword-file notice): "Email alerts waiting: relay not configured" when NotifyWebhookUrl is empty or the SKILLMONITOR_NOTIFY_SECRET variable does not exist, and DownloadsEmailEnabled = true.

PART C - EMAIL ALERT

C1. Persistent queue in SQLite: NotificationQueue table (Id, CreatedUtc, Kind, PayloadJson, Attempts, NextAttemptUtc, SentUtc NULL, LastError NULL, Status: Pending/Sent/Failed). Sending is done by a background service, survives restarts and lack of internet. Backoff between attempts: 1 min, 5 min, 15 min, 1 h (cap 1 h); after 24 attempts, Status = Failed (record an Event, no content). Without the relay URL or the secret: items stay Pending without trying to send and without error; when both exist they start being sent.
C2. Grouping (digest) and limits
   - New Strong findings (after the quarantine attempt) enter a 30 s window (setting DownloadsEmailBatchSeconds) and go out in ONE email with all the files of the window (show up to 20 files; above that "+N more").
   - Deduplication by NotifiedKey ("<normalized path>|<sha256>"): the same file with the same hash never generates an email twice.
   - Limit of 6 emails per hour (setting DownloadsEmailMaxPerHour); the excess stays in the queue and is combined into the next allowed email.
   - Setting: DownloadsEmailEnabled (default true).
C3. Content (through the relay, per the contract above)
   - event "DownloadsAlert", success false, system "SkillMonitor", date yyyyMMdd.
   - subject: "[Skill Monitor] STRONG finding in Downloads - N file(s) - <MACHINE>" (CR/LF removed, at most 120 characters).
   - message (plain text, one line): "N markdown file(s) in Downloads matched STRONG keywords on <MACHINE> (<USER>) at <local date/time with offset>. Quarantined: X. Not quarantined: Y."
   - details: for each file, a line "[QUARANTINED] [Downloads] <name> - <K> findings" (or [NOT QUARANTINED] with the short reason), followed by lines "[PATH] <full path>", "[SHA256] <hash>", "[SIZE] <size>", "[CREATED] <local date>" and up to 10 lines "[FINDING] [<Category>] line <n>: <excerpt>". Footer: "To restore: right-click the item in the Skill Monitor Downloads tab > Restore from quarantine."
   - Do NOT include the file content beyond the excerpts, do NOT attach files, do NOT send any log field.
C4. Hostile text handling (mandatory, with tests): file name, path, and excerpts go through sanitization before entering message, details, or subject:
   - remove/replace control characters and line breaks (CR, LF) and invisible/bidi Unicode characters;
   - excerpt limited to 120 characters; pass through the existing SecretRedactor (secrets become [REDACTED:type]);
   - replace "<" and ">" with "(" and ")" (no HTML or tags in the email);
   - neutralize links: replace "http" with "hxxp" and "://" with "[://]" so the email client does not create clickable links;
   - the file name in details and in the subject is treated the same way.
C5. HTTP client: a single static HttpClient (or the shared client the app already uses), 20 s timeout, X-Auth-Token header, Content-Type application/json, no logging of the header or the secret, error messages without the secret. Any failure only reschedules (backoff) and records an Event, with no exception reaching the UI.
C6. New settings in the SqliteSettingsProvider: DownloadsAutoQuarantine (true), DownloadsEmailEnabled (true), DownloadsEmailBatchSeconds (30), DownloadsEmailMaxPerHour (6), NotifyWebhookUrl (empty). No UI for these settings.


RESTRICTIONS

- Do not change the main skill monitor, the editor, the diff, and Risk beyond what is necessary for editor continuity after a rename.
- Do not refactor beyond what is necessary. No hard-coded paths.
- Tests (in `Tests\SkillMonitor.Tests`; no network, no real relay, no sound, no real Downloads; fake HttpMessageHandler; temporary directories):
  1. Quarantine naming: a.md -> a.md.off; A.MD -> A.MD.off; collision -> "a (2).md.off", "a (3).md.off"; a file that is already .md.off is not renamed; .mdx and .md.off.tmp are not targets; path-limit overflow becomes a handled failure.
  2. Quarantine in a temporary directory: renames in the same directory; self-write registered before; inventory updated preserving Status/dates/versions; rollback if the database fails; locked file (FileStream with FileShare.None) fails with QuarantineError and then succeeds after release; an item with an equal ApprovedSha256 is not renamed; a Strong file after a content change (new hash) is quarantined again.
  3. Restore: asks for confirmation when Strong (logic separate from the UI), stores the approval before renaming, refuses if the destination exists, approval invalid when the hash changes; an external restore causes re-quarantine without a new email and without sound.
  4. NeedsAttention and the sound repeat set (fake clock and sound): quarantined and unseen counts for the tab but does not repeat the sound; a rename failure repeats every 5 min; approved stays out of everything; the sound plays once at detection.
  5. Email composition: payload contract (event, success false, system, date, subject, message, details, no log field); subject without CR/LF and up to 120 characters; excerpts without control characters, without "<" ">", links neutralized, secrets redacted, 120 characters; limits of 20 files and 10 findings per file; message is plain text; no file content beyond the excerpts.
  6. Queue: grouping in the 30 s window (several files, one email); deduplication by NotifiedKey; limit of 6 per hour with the excess combined; backoff 1/5/15/60 min; persistence across instances; without the relay URL or secret it stays Pending without error; 200 = Sent; 401/500/timeout = reschedule; the secret never appears in a log, exception, or stored state.
  7. IsDownloadsTarget predicate and the monitor filter for .md and .md.off.
  Each test must fail if the logic is inverted.


DELIVERABLE

1. Discovery report (include which existing pieces were reused).
2. List of created and changed files, with a before/after diff of the changed ones.
3. Build output (dotnet build of the csproj, absolute path) and the full dotnet test output: 0 errors, 0 new warnings, tests green.
4. Explicit confirmations: (a) no SMTP/email library; (b) the secret comes only from an environment variable and is absent from logs, SQLite, exceptions, and the UI (say where it was verified); (c) no action deletes a file or changes its content; (d) the email carries no file content beyond sanitized excerpts.
5. Example of the JSON payload generated for 2 files (fictitious values, no secret).
6. Notes for the maintainer (an external restore causes a silent re-quarantine; a false positive on security documentation becomes .md.off and can be restored; ".md.off" vs ".mdoff"). Wait for approval before committing.


CHECKLIST

- [ ] Discovery printed before any change; Feature 7 confirmed
- [ ] Monitor handles .md and .md.off; quarantine derived from the name
- [ ] An unapproved Strong becomes .md.off (append ".off"), collision handled, reusing RenameService and self-write, deleting nothing
- [ ] Rename failure: 5 attempts, QuarantineError, retry at reconciliation
- [ ] "Restore from quarantine" with confirmation for Strong and approval by hash
- [ ] .md.off files always listed in the Downloads tab with Status "Quarantined"
- [ ] NeedsAttention, "Downloads (N)" title, tray blinking, and sound repeat as in Part B
- [ ] Email only through the user's HTTPS relay; persistent queue, 30 s digest, dedupe by path+hash, 6 per hour, backoff
- [ ] Hostile text sanitized (control characters, < >, links neutralized, secrets redacted, 120 characters)
- [ ] Missing relay URL or secret never breaks anything; the secret never leaks
- [ ] Build with 0 errors and tests green; no commit, no push, no deploy, app not run
