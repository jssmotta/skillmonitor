# Prompts

The prompts are grouped by purpose. Each file is self-contained: it has absolute rules, context, a Discovery report to print first, scope, restrictions, tests, a deliverable, and a checklist.

| Folder | Purpose |
| --- | --- |
| [`01-Initial/`](01-Initial/) | create the application and the project rule |
| [`02-Features/`](02-Features/) | behavior and capabilities (analysis, rename, filters, Downloads, Info) |
| [`03-UI/`](03-UI/) | tabs, controls, theme, and the custom title bar |
| [`04-Deploy/`](04-Deploy/) | install scripts and release documentation |

## Run order

Folders group prompts by purpose, but prompts depend on each other. Run them in this order.

| Run | Prompt | Needs | What it adds |
| ---: | --- | --- | --- |
| 1 | [01-Initial/01-core-app](01-Initial/01-core-app.md) | - | monitor, inventory, diff, tray, 3 tabs, archive, tests project |
| 2 | [01-Initial/02-project-rule](01-Initial/02-project-rule.md) | 1 | Cursor project rule |
| 3 | [02-Features/01-ai-risk-analysis](02-Features/01-ai-risk-analysis.md) | 1 | AI risk analysis and the Risk view |
| 4 | [03-UI/01-tree-skills-tab](03-UI/01-tree-skills-tab.md) | 1 | Tree Skills tab |
| 5 | [02-Features/02-token-estimates](02-Features/02-token-estimates.md) | 1 | CharCount/TokenEst and background backfill |
| 6 | [03-UI/02-theme-dark-mode](03-UI/02-theme-dark-mode.md) | 3, 4 | ThemeManager and dark theme |
| 7 | [03-UI/03-info-tab-pie-chart](03-UI/03-info-tab-pie-chart.md) | 5, 6 | Info tab, pie chart, Dark mode checkbox |
| 8 | [02-Features/03-grid-context-menu-rename](02-Features/03-grid-context-menu-rename.md) | 1, 6 | context menu, Rename, Archive/Restore |
| 9 | [03-UI/04-est-tokens-grid-column](03-UI/04-est-tokens-grid-column.md) | 5 | Est. Tokens column |
| 10 | [02-Features/04-open-folder-menu-item](02-Features/04-open-folder-menu-item.md) | 8 | "Open this folder..." menu item |
| 11 | [02-Features/05-search-date-filter](02-Features/05-search-date-filter.md) | 1, 6 | date range filter in Search |
| 12 | [03-UI/05-colored-tabs-library](03-UI/05-colored-tabs-library.md) | 6, 7 | SkillMonitor.Controls and colored tabs |
| 13 | [02-Features/07-downloads-monitor](02-Features/07-downloads-monitor.md) | 3, 8, 12 | Downloads tab, keyword scan, sound alert |
| 14 | [02-Features/08-downloads-quarantine-email](02-Features/08-downloads-quarantine-email.md) | 13 | quarantine (.md.off) and email alert |
| 15 | [03-UI/06-pie-click-to-search](03-UI/06-pie-click-to-search.md) | 7, 11 | pie slice opens Search by month |
| 16 | [03-UI/07-timeline-tab](03-UI/07-timeline-tab.md) | 12, 13, 15 | Time-line tab |
| 17 | [03-UI/08-custom-title-bar-library](03-UI/08-custom-title-bar-library.md) | 12 | ChromeForm and TitleBar in the library |
| 18 | [03-UI/09-apply-title-bar](03-UI/09-apply-title-bar.md) | 6, 17 | custom title bar in the app |
| 19 | [02-Features/06-edit-cancel-mark-item-seen](02-Features/06-edit-cancel-mark-item-seen.md) | 13 | Cancel in Edit, mark as seen by button |
| 20 | [02-Features/09-extras](02-Features/09-extras.md) | 7, 13, 18, 19 | Dark mode rebuilds form; Info Re-scan; purge Missing; About |
| 21 | [02-Features/10-ignored-vendor-roots](02-Features/10-ignored-vendor-roots.md) | 1 | IgnoredRoots.json; prune scanner/watcher; inventory cleanup |
| 22 | [02-Features/11-link-contrast-path-ellipsis](02-Features/11-link-contrast-path-ellipsis.md) | 6, 7 | Dark link/status contrast; middle path ellipsis |
| 23 | [02-Features/12-support-markdown-in-skills](02-Features/12-support-markdown-in-skills.md) | 7, 21 | Kind Support for .md under folders named skills |
| 24 | [02-Features/13-info-totals-matrix](02-Features/13-info-totals-matrix.md) | 23 | Info Skills / Support / Total matrix; Newest/Oldest date only |
| 25 | [02-Features/14-info-three-pies](02-Features/14-info-three-pies.md) | 15, 24 | Three pies below the matrix; Search Kind combo |
| 26 | [02-Features/15-do-not-track](02-Features/15-do-not-track.md) | 8, 10, 13 | "Do not track" context menu; IgnoredFiles.json exact-file exclusion |
| 27 | [04-Deploy/01-basic-install](04-Deploy/01-basic-install.md) | all code prompts | Install and uninstall scripts |
| 28 | [04-Deploy/02-documentation-skill](04-Deploy/02-documentation-skill.md) | all | documentation skill from the code |

Runs 1 and 2 are required. Every other prompt is optional, but the "Needs" column must be satisfied first.

## Rules shared by every prompt

- The agent prints a Discovery report before changing anything and stops if a prerequisite is missing.
- No deploy, no publish, no commit, no push. The maintainer reviews the diff.
- The agent never runs the application. Visual validation is done by the maintainer.
- No new NuGet packages unless the prompt names them.
- At most 3 build-and-test cycles, then a gap report.
- Every test must fail if the logic under test is inverted.
- Code, comments, and UI text are in American English.
- All tests live in `Tests/`. Data lives under `C:\SkillMonitor` and nothing writes anywhere else.

## Writing a new prompt

Copy the structure of any existing prompt: ABSOLUTE RULES, CONTEXT, MANDATORY REFERENCE - DISCOVERY, SCOPE, RESTRICTIONS (with tests), DELIVERABLE, CHECKLIST. One prompt, one responsibility. Put it in the folder that matches its purpose and add it to the table above.
