# Categories and File Types

Every file is sorted by its extension into a category folder **directly inside the scanned folder**. [[Rules]] are checked first and can send files somewhere else.

## Categories

| Category | Extensions |
|---|---|
| **Images** | jpg, jpeg, png, gif, webp, bmp, tiff, tif, heic, heif, avif, jxl, svg, ico, psd, xcf, kra, raw, cr2, nef, arw, dng |
| **Documents** | pdf, docx, docm, doc, txt, odt, rtf, xlsx, xlsm, xls, ods, pptx, pptm, ppt, odp, pps, ppsx, csv, md, epub, mobi, eml, msg |
| **Archives** | zip, tar, gz, rar, 7z, bz2, xz, tgz |
| **Videos** | mp4, mkv, mov, avi, wmv, flv, webm, m4v, mpeg, mpg, m2ts, mts — and `.ts` files that are videos (see below) |
| **Music** | mp3, wav, flac, aac, ogg, wma, m4a, opus, aiff |
| **Code** | py, ipynb, js, ts (TypeScript), jsx, tsx, html, htm, css, cpp, c, h, java, rb, go, rs, php, sh, bash, json, yaml, yml, toml, xml, sql, r, swift, kt, dart |
| **Programs** | exe, msi, dmg, pkg, apk, appimage, deb, rpm, flatpakref |
| **Disk Images** | iso, img |
| **Others** | everything else, and files without an extension |

### `.ts` — video or TypeScript?

`.ts` is used both for TypeScript source code and for MPEG transport stream videos (TV and screen recordings). Simple Organizer looks at the content: a transport stream repeats the byte `0x47` every 188 bytes. Videos go to **Videos/TS**, source code to **Code/JavaScript**. For online-only cloud files the content is not read (that would download the file); there a size of 1 MB or more counts as video.

## Sub-categories

With **Use sub-categories** turned on (sidebar → Scan), files go one level deeper. Off by default; it does not affect [[Rules]].

| Category | Sub-folders |
|---|---|
| Images | Photos, GIFs, Vector, Icons, Editing, Raw |
| Documents | PDFs, Word, Spreadsheets, Presentations, Text, Ebooks, Email |
| Archives | ZIP, RAR, 7Zip, TAR |
| Videos | MP4, MKV, AVI, MOV, WMV, WebM, FLV, MPEG, TS |
| Music | Lossless, MP3, AAC, OGG, WMA |
| Code | Python, JavaScript, Web, Java, C_CPP, Go, Rust, Ruby, PHP, Swift, Dart, Shell, Config, SQL, R |
| Programs | Windows, macOS, Android, Linux |

Example: `holiday.heic` → `Images/Photos/holiday.heic`, `setup.exe` → `Programs/Windows/setup.exe`.

## Files that are never moved

| Kind | Examples | Why |
|---|---|---|
| System files | `desktop.ini`, `Thumbs.db`, `.DS_Store`, `.directory`, files with the Windows *System* attribute | Moving them breaks folder icons and views |
| Shortcuts | `.lnk`, `.url`, `.desktop`, `.webloc` | Moving them would empty your Desktop |
| Downloads in progress | `.crdownload`, `.part`, `.partial`, `.download`, `.opdownload`, `.!ut`, `.!qb` — and the file the download will become (Firefox creates it empty at the start) | The download would break |
| Temporary files | `.tmp`, `.temp`, lock files of Microsoft Office (`~$Report.docx`) and LibreOffice (`.~lock.Report.odt#`) | A program still has them open |
| Hidden files | dot-files, files with the Windows *Hidden* attribute | Only moved when **Include hidden files** is on |
| Simple Organizer itself | `simple_organizer.exe` | The folder it sits in is organised normally |

The log shows how many files were left alone after each scan.

## When a category folder cannot be used

A file without extension that has the name of a category folder (`Documents`, `Others`) is part of the scan: it is moved to `Others` **first**, so the folder can be created (since v3.5.1). If several such files are in each other's way (`Documents` and `Others`), they are moved in the right order (since v3.5.2). Undo puts them back under their old names.

The scan reports a target folder once, and plans no files for it, when

- a **file** with the folder's name exists that is not moved itself (e.g. a download still in progress) — rename or move that file. If you set such a file to **Don't move** after the scan, Organize reports the folder once and leaves its files in place; or
- the folder is a **link or junction pointing outside** the scanned folder — files would end up somewhere else, possibly on another drive.
