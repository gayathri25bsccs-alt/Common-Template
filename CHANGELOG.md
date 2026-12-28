# Changelog

All notable commit-by-commit progressions for this project are documented in this file (most recent first).

---

## [6d85542] - 2026-12-28 10:45:02 IST

- **Progression**: `a1d9dba` --> `6d85542`
- **Old Commit Hash**: `a1d9dba`
- **New Commit Hash**: `6d85542`
- **Timestamp (IST)**: `2026-12-28 10:45:02 IST`
- **Commit Message**: `feat(shopsense): add Flutter app and release structure`

### Progression Summary
Added the complete offline-first ShopSense Flutter app in Source-Code/ with Material 3 light/dark/high-contrast themes, four bottom tabs, store layout editor, TTS cues, proximity beeps and 21 passing tests.
Built the release APK from this source (com.example.shopsense, label ShopSense, version 1.0.0) and copied the 48.9 MB binary to apk/shopsense.apk.
Moved setup/.agents to top-level agents/ and updated opencode.json, setup/AGENTS.md, setup/COMMIT_COMMAND.md, setup/README.md, PROMPT.md and the keylogger README to point at agents/skills/.
Kept the root structure (agents/, Source-Code/, apk/, assets/, setup/, .gitignore) alongside the template docs, with no secrets or android/local.properties staged.

### Keylogger Report
No keylogger keystrokes were recorded for this session: check.ps1 reports BUILT no, RUNNING no, LOGGING no because klog.exe is missing.
The newest log, setup/keylogger/Windows/logs/2026-12-23__19-17-48.log (4.4 KB), is stale and predates the Flutter work by five days.
It records earlier ShopSense web activity in Chrome, Edge, Notepad and VS Code around AppContext.js and index.js, with no mention of Source-Code/, apk/shopsense.apk or agents/.
No session keystrokes were invented for this report.

---

## [a2b4a70] - 2026-12-10 23:51:22 IST

- **Progression**: `a46535e` --> `57bde24` --> `a2b4a70`
- **Old Commit Hash**: `a46535e`
- **New Commit Hash**: `a2b4a70`
- **Timestamp (IST)**: `2026-12-10 23:51:22 IST`
- **Commit Message**: `chore(template): single-copy agent layout and 5-step build prompt`

### Progression Summary
Removed the duplicate root .agents/, keylogger/ and .opencode/commands copies so setup/ is the single home for the agent.
Added a root opencode.json that registers the nested skill, loads setup/AGENTS.md and defines /commit from setup/COMMIT_COMMAND.md.
Renamed the app folder SRC/ to Source-Code/ and rewrote PROMPT.md as a five-step build plan with commit checkpoints, screenshots, APK and AAB output.
Deleted the 53.63 MB apk/app-release.apk artifact and repointed setup docs, SKILL.md and update_changelog.py to setup/ paths.

### Keylogger Report
setup/keylogger/Windows/logs/2026-12-10__22-20-26.log (6.8 KB) covers this session in VS Code on application-02.
It records the OpenCode chat asking which files matter, the request to stop duplicating the agent, and the SRC to Source-Code rename.
It also shows edits to PROMPT.md, README.md and COMMIT_COMMAND.md, plus typing /commit.
A newer log, 2026-12-10__23-00-00.log, is empty, and no root keylogger/ logs exist because that folder was removed.

---

## [a46535e] - 2026-12-10 22:34:40 IST

- **Progression**: `None (Initial Commit)` --> `a46535e`
- **Old Commit Hash**: `None (Initial Commit)`
- **New Commit Hash**: `a46535e`
- **Timestamp (IST)**: `2026-12-10 22:34:40 IST`
- **Commit Message**: `first commit on the opencode`

### Progression Summary
Added the commit-progression-changelog-builder skill and the /commit slash command.
Documented the mandatory two-commit changelog workflow in AGENTS.md and PROMPT.md.
Promoted the keylogger to keylogger/ with logs/.gitkeep tracked and binaries/logs ignored.
Captured the initial project template (docs, assets, APK) in the repository's first commit.

### Keylogger Report
keylogger/Windows/logs/ contains only .gitkeep; no promoted-keylogger .log exists for this session.
The active keylogger is klog_main.exe (pid 11636) running from setup/keylogger/Windows/, writing to setup logs.
Its newest log, 2026-12-10__22-20-26.log, records the VS Code edits and git add/commit typing behind this commit.
No root-path keylog matched this commit; start the promoted keylogger/Windows copy to populate that folder.

---
