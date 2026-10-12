# Getting Started

## Your first run

1. **Start Simple Organizer.** The last folder you used is selected automatically (the first time: your `Downloads` folder — also when it was moved to another drive or has a localised name).
2. **Choose a folder** with **Browse…** at the top. If drag-and-drop is available, you can also drop a folder on the path field (see [[Building from Source]]).
3. **Scan** (`Ctrl+R`). Nothing is moved yet. The **Preview** tab lists every file that would move and its destination folder.
4. **Check the preview.** Right-click a row to open the source or destination folder, or to copy a path.
5. **Organize** (`Ctrl+O`). A confirmation shows how many files and how much data will be moved. Confirm, and the files are moved into category folders inside the scanned folder.

Changed your mind? **Undo last** (`Ctrl+Z`) puts every file back where it was — see [[Undo and History]].

## The window

| Area | What it does |
|---|---|
| **Top bar** | Folder to organise, **Browse…**, light/dark theme |
| **Sidebar → Scan** | Scan subdirectories, include hidden files, use sub-categories, limits — see [[Scanning]] |
| **Sidebar → Staging** | Staging mode, **Commit**, **Revert** — see [[Staging Mode]] |
| **Sidebar → Auto-organize** | Run on a schedule — see [[Auto-Organize]] |
| **Buttons** | **Scan**, **Organize**, **Undo last**, **History…** |
| **Preview tab** | Planned moves of the last scan |
| **Duplicates tab** | Byte-identical files — see [[Duplicates]] |
| **Log tab** | Everything that happened, colour-coded; keeps the newest 5 000 lines |
| **Rules tab** | Your own sorting rules — see [[Rules]] |
| **Status bar** | READY / WORKING, progress, shortcuts |

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+R` | Scan |
| `Ctrl+O` | Organize |
| `Ctrl+Z` | Undo last run (not while typing in a number field) |
| `Ctrl+Q` | Quit (waits for a running task) |

Shortcuts also work with Caps Lock on. They do nothing while a task is running or a dialog is open.

## Good to know

- **Nothing is deleted or overwritten.** If a file with the same name already exists in the destination, the moved file gets a `_1`, `_2` … suffix.
- **One task at a time.** While a scan or move is running, all other buttons are disabled.
- **Closing during a task** waits until the task has finished, so no file is left without an undo record.
- Some files are **never moved**: system files, shortcuts, Office and LibreOffice lock files and downloads that are still running — see [[Categories and File Types]].
