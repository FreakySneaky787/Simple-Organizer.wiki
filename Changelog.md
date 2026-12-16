# Changelog

Full release notes and downloads: [Releases](https://github.com/FreakySneaky787/Simple-Organizer/releases).

## v3.6.2 — Bug-fix release

Fixes #115 – #128, found in a code review of v3.6.1.

- A settings file that is locked for a moment or damaged is no longer replaced by the defaults; a damaged one is kept as `settings_corrupt_<time>.json` (#115)
- A run that cannot be written to the history (disk full) is reported, instead of a later Undo undoing the run before it (#116)
- Undo leaves a file alone that was replaced or changed after the run (#119)
- A rule changed during Trash or Commit clears the outdated Preview (#117); Cancel just as an automatic scan finishes is no longer lost (#118)
- **Linux:** a broken symbolic link in a target folder is no longer replaced (#120); a `%` or backslash in the program path no longer breaks the login entry (#128, fix by @jay23606 in #129)
- Without a tray, messages and errors appear again after the window is restored from the taskbar (#121); a warning shown while hidden is no longer replaced by a later success (#122)
- The tray's Auto-organize check mark follows the window (#123); the one-time tray hint appears on Windows (#124); Quit while the folder picker is open waits for it (#125)
- Organize now and automatic runs say when they wait for an unorganised Preview; the sidebar shows "Waiting" (#126)
- **Windows:** Start at login shows the right state after the entry was turned off in Task Manager, and ticking it again turns it back on (#127)

## v3.6.1 — Bug-fix release

Fixes #108 – #114, found in a code review of v3.6.0 – mostly the background mode.

- **Linux:** the tray menu works with the AppIndicator and GTK tray (GNOME, Simple OS) (#108)
- While the window is hidden in the tray, messages appear as system notifications; an error no longer opens an invisible dialog that held back every later automatic run – it is shown when you open the window (#109)
- Quit with a dialog open no longer makes the close button quit later instead of going to the tray (#110)
- Cancel during the last file no longer reports a finished run as cancelled; errors of a cancelled run are reported (#111)
- Duplicates of sorted files: files inside the sorted folders that only match each other in size are no longer hashed on every scan (#112)
- Start at login is no longer moved to every copy of the app you start; it is repaired only when its program is gone (#114)
- Build steps for the exe install `pystray` and `Pillow` (#113)

## v3.6.0 — Feature release (the last one)

Closes #87, #88, #89. Simple Organizer is now **feature-complete**: future versions fix bugs only.

- **Cancel** a running scan or Organize; files moved so far stay undoable (#89) — see [[Scanning]]
- **Emptied folders are removed** after recursive runs, and Undo re-creates them; option **Remove emptied folders**, on by default (#87)
- **Duplicates of files you already sorted**: new downloads are compared with your category and rule folders (#88) — see [[Duplicates]]
- **Keep running when closed**: the app stays in the system tray and Auto-organize keeps going — see [[Auto-Organize]]
- **Start at login** on Windows and Linux
- The Debian package recommends the tray packages; the Windows exe bundles them
- New test suites `test_v360.py` and `test_gui_v360.py`

## v3.5.3 — Bug-fix release

Fixes #90, #101, #102, #104, #105.

- **Don't move** is kept per folder: picking the same folder again, or another folder and back, no longer clears it; entries of deleted files are dropped at the next scan (#101)
- Automatic runs no longer switch to the Preview and Log tabs, and they skip a run while a manual scan that was not organised yet is shown (#105)
- A file named like the first folder of a nested rule target (`Work` → `Work/Archive`) is no longer left as `Work.organizing` when the move fails; Undo gives it its own name back (#104)
- Windows: Undo gives a file named like a category folder in another case (`others`) its own name back instead of `others_1` (#102)
- History shows the year for runs from an earlier year (#90)

## v3.5.2 — Bug-fix release

Fixes #91 – #99.

- Several files named like category folders (`Documents`, `Others`) are moved in the order they need (#91)
- A blocking file set to **Don't move** gives one clear message per folder instead of an error per file; staged files stay staged until it is gone (#92)
- A scanned folder named like a rule's target folder (`New`) keeps its files in place instead of planning `New/New` (#93)
- Windows: recursive scans recognise category folders in any case (`images`) (#94)
- Name conflicts keep compressed tar extensions: `backup_1.tar.gz` (#95)
- Filename patterns: only `*` and `?` are wildcards; brackets match themselves (#96)
- Linux: file names that are not valid UTF-8 work in **Export CSV** and the built-in Trash (#97, #98)
- Undo keeps track of a file named like its own folder (`Others/Others`) even if moving it back fails (#99)

## v3.5.1 — Bug-fix release

Fixes #81 – #86.

- **Don't move** is saved with the settings and kept after a restart — automatic runs no longer move those files (#82)
- Duplicates are only trashed if the kept copy still has the **same content** (SHA-256), not just the same size; a hard link is not a second copy (#86)
- History, staging list and settings are flushed to disk before they replace the old file, so a power cut cannot leave them empty (#83)
- A file without extension named like a category folder (`Others`, `Documents`) is moved first instead of blocking the folder; Undo restores its name (#81)
- Scanning a folder named like a category (`Downloads/Images`) no longer plans `Images/Images` — those files are already in place (#84)
- Recursive scans skip the target folders of enabled rules, like the category folders (#85)

## v3.5.0 — Feature release

Fixes #65 – #76, adds #77 – #80.

- **Don't move**: keep single files where they are (Preview: `Space`, `Delete` or right-click) — also in later scans and automatic runs of the folder
- **Filter and sort** the Preview (`Ctrl+F`, click a column heading)
- **Rules with several conditions** — all must match
- **Export CSV** of the scan result (Excel-friendly; file names are never read as formulas)
- History shows the **folder** of every run and can open it; Undo last names the run it undoes
- After an undo, Auto-organize can be paused so it does not sort the files again
- An unplugged drive at start no longer makes Auto-organize switch to Downloads
- Changing scan options or rules clears an outdated preview
- Files removed after the scan are skipped, not errors; no empty folders after failed moves or commits; readable error texts
- "Open destination folder" only when the folder exists; corrected tooltip and Commit text
- About twice as fast to start; `Ctrl+1`–`Ctrl+4`, `F5`
- Regression tests in the repository, GitHub Actions on Windows (Python 3.11 and newest)
- Debian package (`.deb`) for Debian 12+, Ubuntu and Simple OS, tested in Debian 12 on every push

## v3.4.5 — Bug-fix release

Fixes #52 – #64.

- `rules.json` saved as ANSI or UTF-16 no longer stops the app from starting; it is backed up instead
- `rules.json` / `settings.json` with a byte order mark (Notepad, PowerShell) are read correctly
- Read-only files can be moved to another drive, and never leave a second copy behind
- Drives that cannot store timestamps (FAT, exFAT, network shares) no longer make moves fail
- A damaged history file no longer blocks **Undo last**
- File systems without file locking no longer report "already running"
- Junctions are never followed, also with Python 3.11
- Trash only removes a duplicate if the copy you keep still exists
- No freeze after trashing many duplicates
- Extension rules accept `.pdf` and `*.pdf`; lists like `pdf, docx` are refused
- LibreOffice lock files and the empty placeholder of a running Firefox download are left alone
- A message on top of a dialog no longer makes the main window clickable
- First start opens the real Downloads folder, also when it was moved or has a localised name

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
