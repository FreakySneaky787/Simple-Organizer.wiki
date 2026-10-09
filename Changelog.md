# Changelog

Full release notes and downloads: [Releases](https://github.com/FreakySneaky787/Simple-Organizer/releases).

## v3.4.4 — Bug-fix release

Fixes #29 – #51.

- Moves across drives never leave stray copies or overwrite files
- Only one instance runs; a second start brings the window to the front
- Manual and automatic runs are limited separately in the undo history; automatic runs are marked
- Undo from History asks first; undo still follows files moved by runs that dropped out of the list
- Runs are numbered — a wrong system clock cannot reorder the history
- Staging mode does not download online-only OneDrive files
- Commit / Revert never recreate a renamed or deleted folder
- Shortcuts (`.lnk`, `.url`, `.desktop`, `.webloc`) are never moved
- Category folders that link outside the scanned folder, or are blocked by a file, are reported
- `.ts` videos detected by content; new types (HEIC, AVIF, e-books, e-mails) and categories **Programs** and **Disk Images**
- Hard links count once in duplicate detection
- Unexpected errors: notification, log and `error.log`
- Dialogs and notifications always stay above the main window; Recycle Bin questions open above the app
- Auto-organize shows when the folder is missing; Ctrl+Z in number fields no longer opens Undo
- A damaged `rules.json` is never overwritten; settings write failures are reported once
- Window position restored only on Windows (no creeping window on X11)

## v3.4.3 — Bug-fix release

Fixes #14 – #28.

- The folder containing the exe is organised again (regression in v3.4.2)
- Online-only cloud files are not downloaded by the duplicate check
- Large scans keep the window responsive; the log keeps 5 000 lines
- Undo follows files that a newer run moved again
- Confirmed unusual folders are remembered, also for Auto-organize
- Window size, position and maximised state are remembered
- Linux: per-volume Trash, `XDG_CONFIG_HOME` / `XDG_DATA_HOME`
- Shortcuts work with Caps Lock; warning for `C:\Users` / `/home`

## v3.4.2 — Safety & reliability release

- Closing during a task waits for it; history and staging list are written during the run and atomically
- Undo keeps files it could not restore; a locked `rules.json` no longer wipes the rules
- System files, Office lock files and running downloads are never moved; Git repositories and junctions are skipped
- Confirmation before organising drive roots, home, system folders or Git repositories
- One task at a time; scheduled runs wait for open dialogs
- Multi-part extension rules (`tar.gz`), invalid rule targets rejected, history in local time

## v3.4.1 — Bug-fix release

- Scheduled scans could skip the confirmation for the next manual scan
- Rules could move files outside the scanned folder
- "Move to Trash" could delete permanently on drives without a Recycle Bin
- Staging fixes (organising twice before Commit, failed entries kept)
- "Undo last" and History always agree

## v3.4.0 — UI refresh

- New layout: folder bar, sidebar, tabs, status bar
- Light and dark theme with rounded controls, Phosphor icons
- In-app dialogs and notifications, −/+ number fields, colour-coded log
