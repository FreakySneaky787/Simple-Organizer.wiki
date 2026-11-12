# FAQ and Troubleshooting

## General

**Does Simple Organizer delete files?**
No. It only moves files. Duplicates you choose go to the Recycle Bin / Trash. See [[Safety]].

**I organised by mistake — how do I get my files back?**
Press **Undo last** (`Ctrl+Z`), or pick the run in **History…**. See [[Undo and History]].

**Can I keep the exe in my Downloads folder and organise Downloads?**
Yes. The exe itself is never moved; everything else in the folder is organised normally.

**Does it need internet or run in the background?**
No internet at all. Since v3.6.0 it can keep running in the system tray when you close the window, and start at login — both are off by default, see [[Auto-Organize]].

## Project and plans

**What is planned next?**
Simple Organizer is **feature-complete since v3.6.0**: new releases fix bugs only, while the developer focuses on [Simple OS](https://github.com/FreakySneaky787/Simple-OS). The next release is **v3.6.1**, a bug-fix release mostly for the background mode (tray) – see the [v3.6.1 milestone](https://github.com/FreakySneaky787/Simple-Organizer/milestone/3) (#108 – #114). Known problems in v3.6.0: on some Linux desktops the tray menu may not react (#108), and while the window is hidden in the tray, messages are not shown (#109) – open the window from the tray or start the app again.

What may still come later is packaging and maintenance work, not new features:

- Flatpak / AppImage packages for Linux
- a code-signed Windows exe
- running the test suites on Linux in GitHub Actions

**Is the project abandoned?**
No. Bug reports are still read and fixed, and pull requests are welcome — answers may just take a little longer.

**Can I still suggest a feature?**
You can open an [issue](https://github.com/FreakySneaky787/Simple-Organizer/issues), but new features are unlikely to be added. Many wishes can already be covered with [[Rules]] (by extension, name, size or age) and [[Auto-Organize]].

**Will there be a macOS version?**
No, macOS is not supported. Simple Organizer runs on Windows 10/11 and Linux.

**Is it free?**
Yes — free and open source under the MIT License. No account, no ads, no telemetry, no internet connection.

**How do I update?**
Download the new version from the [Releases page](https://github.com/FreakySneaky787/Simple-Organizer/releases): replace the exe on Windows, or install the new `.deb` on Debian/Ubuntu. Settings, rules and history are kept — see [[Installation]]. There is no automatic update check.

**Which version do I have?**
It is shown in the window title and at the top of the sidebar (e.g. `v3.6.0`). What changed in each version is in the [[Changelog]].

## "Why wasn't my file moved?"

Check the **Log** tab after the scan — skipped files are counted there. Common reasons:

| Reason | See |
|---|---|
| It is a system file, shortcut, temporary file or a download in progress | [[Categories and File Types]] |
| It is hidden and **Include hidden files** is off | [[Scanning]] |
| It is in a sub-folder and **Scan subdirectories** is off | [[Scanning]] |
| It is inside a Git repository, a link/junction or a category folder | [[Scanning]] |
| A file with the category folder's name blocks the folder | [[Categories and File Types]] |
| The category folder is a link pointing outside the scanned folder | [[Categories and File Types]] |
| A scan limit (depth, folder count, timeout) was reached | [[Scanning]] |
| It is already in the right folder | — |

**My file went to the wrong category.** Add a [[rule|Rules]] — rules are checked before the normal sorting. `.ts` files are detected by content: videos go to `Videos/TS`, TypeScript to `Code/JavaScript`.

## Messages

**"… is an unusual folder" / "Scan this folder anyway?"**
You are scanning a drive root, a home folder, a system folder or a Git repository. Organising it can move files programs rely on. Confirm only if you really mean it; the answer is remembered.

**"Auto-organize paused"**
Either the folder was not found (drive unplugged?) or it is an unusual folder you have not confirmed yet. See [[Auto-Organize]].

**"Simple Organizer is already running."**
Only one instance can run. Switch to the open window (it is usually brought to the front automatically).

**"rules.json could not be read" / "Rules not available"**
Another program (sync client, virus scanner) had the file locked. Try again in a moment. See [[Rules]].

**"… online-only … not staged"**
OneDrive placeholders are not staged because that would download them. Organise without staging mode. See [[Staging Mode]].

**"Something went wrong"**
An unexpected error happened. The details are in `error.log` — please [open an issue](https://github.com/FreakySneaky787/Simple-Organizer/issues) and attach it. See [[Data and Settings]].

## Windows

**SmartScreen / Defender warns about the exe.**
The exe is not code-signed. Right-click → **Properties** → **Unblock**, or **More info → Run anyway**. You can verify the download — see [[Installation]].

**Duplicates on a network drive cannot be trashed.**
Network drives have no Recycle Bin, so Simple Organizer leaves those files in place instead of deleting them permanently.

## Linux

**There is no tray icon / closing the window only minimises it.**
The tray needs `pystray` and `Pillow` (the .deb recommends them) and a desktop with a tray. On GNOME install the AppIndicator extension. Without a tray, closing the window minimises it instead of hiding it.

**Is there a Linux binary?**
Not on GitHub at the moment — run from source or build it yourself. See [[Installation]] and [[Building from Source]].

**Dialogs have square corners.**
Rounded corners need window transparency, which is only available on Windows.

**Drag and drop does not work.**
Install `tkinterdnd2` (`pip install tkinterdnd2`). See [[Building from Source]].
