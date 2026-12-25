# Orthrus-FM

> This repository publishes the Orthrus-FM packages ([releases](https://github.com/ericgur/Orthrus-FM-Releases/releases)) and this
> guide. The source code and the development documents are in a separate, private repository.

A fast, keyboard-driven, cross-platform dual-panel file manager in the spirit of Total Commander,
for Windows, macOS and Linux. Written in C++20 with Qt 6.

> Status: version 1.0, feature match with Total Commander; see the
> feature inventory, the roadmap and the [changelog](CHANGELOG.md) for what each version brought.

## Installing

Downloads are on the [releases page](https://github.com/ericgur/Orthrus-FM-Releases/releases). Every
platform has a **portable** package (unpack and run; nothing else to install) and an
**installer**:

| Platform | Portable | Installer |
|---|---|---|
| Windows 10/11 x64 | `OrthrusFM-<version>-windows-x64.zip`: unpack anywhere, start `OrthrusFM.exe` | `OrthrusFM-<version>-windows-x64-setup.exe`: installs for the current user (no administrator rights) or, if you choose so, for all users (Program Files), with Start menu entry and uninstaller; run over an existing installation, it updates it without any questions (a running Orthrus-FM is closed) and says when it is done; an installation for all users can exclude the program folder from Microsoft Defender scans (faster start; checked by default) |
| macOS 13+ (Apple Silicon) | `OrthrusFM-<version>-macos-arm64.zip`: unpack, move `OrthrusFM.app` where you like | `.dmg` (drag `OrthrusFM.app` to Applications) or `.pkg` (installs into Applications) |
| Linux x64 | `OrthrusFM-<version>-linux-x64.zip`: unpack, start `OrthrusFM/OrthrusFM`; Qt and the other libraries are included | `sh OrthrusFM-<version>-linux-x64-setup.sh`: installs into `~/.local/opt/Orthrus-FM` with a menu entry and `~/.local/bin/orthrus-fm` (as root: `/opt/Orthrus-FM`); `--uninstall` removes it |

First start of a download:

- **Windows**: the program is not code-signed, so SmartScreen may warn: "More info" > "Run anyway".
- **macOS**: the app is signed with a self-signed certificate (no Apple Developer ID, not
  notarized). Open it the first time with Control-click > Open, or remove the quarantine flag:
  `xattr -dr com.apple.quarantine /Applications/OrthrusFM.app`. Since 1.2.0 every version has the
  same signature, so the permissions you give (Full Disk Access, Documents, Downloads, ...) stay
  after updates; give them once more after updating from a version before 1.2.0.
- **Linux**: the portable build needs a C library (glibc) at least as new as the one of the
  build machine (Ubuntu 26.04 for the published packages). It brings Qt and its libraries but
  uses what every desktop has from the system (GLib, GTK, fontconfig, X11/Wayland, CUPS); the
  setup script names any that are missing.

**Updates**: every 7 days (Options > Misc) and with Help > Check for Updates, Orthrus-FM asks
GitHub for the latest release; "Update Now" downloads it, closes the program, puts the new version
in place and starts it. A copy installed with the Windows installer is updated by the new
installer, without its pages (only the progress shows; for an installation for all users in
Program Files, Windows asks for permission); portable packages are replaced file by file when
their folder is writable; a Linux .deb is updated by hand. On macOS "Restart to Update" installs
the release's .pkg into Applications (macOS asks for an administrator password) and starts the
new version. After the restart Orthrus-FM says whether the update was installed (and if not, where
the log is).

**Sizes** with a unit (free space, totals, progress) are shown in KB, MB, GB, TB of 1024 bytes, as
Windows and TC show them; Options > Data Formats > Size units switches to kB, MB, GB, TB of 1000
bytes (as drives are labeled and macOS counts) or to KiB, MiB, GiB, TiB. The releases are in the public
repository [Orthrus-FM-Releases](https://github.com/ericgur/Orthrus-FM-Releases), so no GitHub
account is needed. To build from source, see DEVELOPMENT.md in the source
repository.

## Using Orthrus-FM

Orthrus-FM works like Total Commander: two file panels side by side, the active one is the
**source** and the other the **target**. If you know TC, the keys are the same.

- **Moving around**: arrow keys, Home/End, Enter opens a folder or file, Backspace goes up, Tab
  switches panels; Alt+F1 / Alt+F2 open the drive list, Ctrl+D the directory hotlist, Alt+Down
  the history, Ctrl+T a new folder tab. The path above each panel is a breadcrumb bar: click a part
  to go there, a separator for the subdirectories, beside the path to type one, a double click
  on it for the hotlist; Alt+F11 / Alt+F12 open it from the keyboard. The mouse's back and forward buttons walk the history of the panel
  under the mouse. The drive list includes network shares and removable media (on Linux also the
  desktop's network places) and the trash; a new installation's hotlist holds the home folder, Documents,
  Downloads, Desktop and Pictures, and the hotlist checks the current folder's entry. A right
  click on the separator between the panels picks a split (20/80 ... 80/20) or shows the vertical
  button bar; the vertical button bar's own right-click menu offers the splits too.
- **Links**: symbolic links and Windows shortcuts show `<LNK>` as their size and their target in
  the tip; Enter on a shortcut to a folder opens the folder. Enter checks a symbolic link again
  when it is pressed: a link listed while its folder could not be reached (a network volume
  mounted without permission) opens the folder once it can be reached, without Ctrl+R, and an
  unreachable target gives a message.
- **Selecting**: Insert or Space marks files (Space on a folder also measures it; a spinner shows
  in its Size column when that takes longer than half a second, Esc stops), Num+ / Num- / Num*
  mark by pattern, Ctrl+A marks all, Alt+'+' / Alt+'-' (also of the main keyboard; Command on
  macOS) mark and unmark the extension under the cursor; with the option "Mark with the right mouse
  button", holding the right button for 0.7 seconds opens the context menu. Names sort naturally by
  default (file2 before file10; Options > Display). On Windows, Options > Display can also show
  old all uppercase 8.3 names lowercase except the first letter (`TEST.TXT` as `Test.txt`), as TC.
- **File operations**: F3 view (Lister), F4 edit, F5 copy, F6 move/rename, F7 new folder
  (`a|b` several, `<1-10>[C]` or `<[YMD] photos` from name templates, see the "±" button),
  F8 delete (to the trash; Shift+F8 permanently; on network volumes, which have no trash, F8 asks
  to delete permanently), Shift+F6 rename in place, Ctrl+M Multi-Rename
  Tool, Alt+F5 pack (macOS: Control+Command+F5, since Command+F5 is VoiceOver), Alt+F9 unpack,
  Alt+F7 find files ("Feed to listbox" shows the results in the panel; F2, Ctrl+R or the back button
  return to the folder), Ctrl+F FTP/SFTP. In the Pack dialog the archive name follows the chosen
  packer (an existing archive of that name is updated), "Split into volumes" writes
  `name.zip.001`, `.002`, ... of the size you type or pick (CD, DVD, Blu-ray, FAT32), and
  "Configure..." opens Options > Packer (default levels, ZIP and 7z methods, encryption, testing
  after packing, opening archives with Enter). Volume sets (`.001`, `.part1.rar`) open from their
  first file. In the F5/F6 dialog and
  the Multi-Rename Tool, Enter starts (the Multi-Rename Tool closes when it is done).
  "Only files of this type" takes masks with exclusions (`*.txt | old\`), paths (`\sub\*.txt`,
  `sub\**\`; `| \` leaves out the files of the current folder), related files (`*.jpg>*.cr2`) and
  saved searches of Find Files (`>Name`, also in Select Group, Synchronize Directories and
  the colors by file type);
  Shift+F5 with several files can ask a new name for each file. Options (F5/F6 dialog) sets
  what happens with existing files for the whole operation (Save makes it the default) and
  whether read-only, hidden and system files are overwritten and unreadable files skipped
  without asking; Verify compares every copy with its original. Copies from search results or
  the branch view can keep their subdirectories, and with folders selected in the target panel
  F5 copies into all of them. When a file
  exists, the dialog offers overwrite, skip, rename, append and more; F3 / Shift+F3 view the two
  files and Ctrl+F3 compares them, "Custom fields" shows more about both (e.g. picture sizes).
  Dragging with Ctrl+Shift (macOS: Command+Option) creates links. Files dragged out of an
  archive are unpacked as with F5 (packed, when dropped on another archive); other programs get
  them unpacked to a temporary folder.
- **As administrator / as root**: when copying, moving, deleting or creating a folder (F7) fails
  for lack of rights, the error offers "As Administrator" (macOS and Linux: "As Root"). After the
  system's password prompt (UAC, macOS's administrator prompt, pkexec) a helper without windows
  repeats the step and does the rest of the operation with full rights; the password is asked once
  per session, and the helper ends with Orthrus-FM. Files the helper creates in your folders
  belong to you (macOS, Linux: to the owner of the folder they are created in).
- **Root / administrator** (Windows and Linux): Commands > Restart as Administrator (Linux: Restart
  as Root) starts Orthrus-FM again with full rights after the system's password prompt. A red
  strip below the button bar and the window title show it, and the drive list also offers root's
  home (`~root`). macOS does not support programs with windows running as root, so the command is
  not offered there; use "As Root" in the operations instead.
- **Quick search**: by default Ctrl+Alt+letters (TC's default) jump to matching names, plain
  letters go to the command line at the bottom; Options > Quick Search offers Alt+letters (the
  menu then opens with F10; further Alt+letters go on searching in the search box) or plain
  letters. Each typed letter moves the cursor to the first matching name from the top; Up/Down
  go to the other matches. Enter opens the entry (with the filter on too), Esc only closes the search box and keeps the
  cursor and a filter (a second Esc in the list removes the filter). Ctrl+S filters the list (the
  Filter switch in the search box stays on until switched off).
- **Esc in a file list** clears the command line, as in TC.
- **cd in the command line** takes folders, archives and folders inside them; the path of a file
  goes to its folder with the cursor on the file, and a path that does not exist goes to its
  nearest existing parent folder (as in TC).
- **Names to the clipboard**: Ctrl+Shift+Up copies the name under the cursor, Ctrl+Alt+Shift+Up
  its base name without extension.
- **Commands everywhere**: every menu item is a named command (`cm_Copy`, ...) that can be typed in
  the command line, put on the button bar or given another key (Configuration > Options > Misc).
  Help > Keyboard lists all keys.
- **Terminal**: Commands > Open Terminal starts the terminal chosen in Options > Viewer/Editor:
  the common terminals of the system that are installed (Windows Terminal, PowerShell, Git Bash;
  iTerm2, Ghostty, WezTerm, kitty; GNOME Terminal, Konsole, Ptyxis, ...) or your own command line,
  in which `%P` stands for the folder.
- **macOS privacy**: without Full Disk Access, macOS asks before Orthrus-FM opens Desktop,
  Documents, Downloads and external volumes and keeps some folders closed (the trash too); at the
  start Orthrus-FM offers to open the System Settings page (Configuration > Full Disk Access does
  it any time).
- **Trash**: Commands > Trash or the drive list shows the trash in a panel (Windows recycle bin,
  Linux and macOS trash): F5 copies out, F8 deletes for good, Restore from Trash in the context
  menu moves entries back (on macOS where the trash recorded the original folder, as the Finder's
  Put Back).
- **macOS keys**: the standard Mac keys work: ⌘C / ⌘X / ⌘V copy, cut and paste files, ⌘T / ⌘W
  open and close tabs, ⌘⇧[ / ⌘⇧] switch tabs, ⌘↑ goes to the parent folder, ⌘↓ or ⌘O opens,
  ⌘F searches, ⌘⌫ moves to the trash, ⌘⇧N makes a folder, ⌘I shows properties, ⌘Y views the
  file, ⌘1 / ⌘2 / ⌘3 switch the view, ⌘⇧. shows hidden files, ⌘⇧G edits the path, ⌘K connects
  to a server. Total Commander's other Ctrl keys are on Command too, and all of them also on
  Control (⌃), where they sit on a PC keyboard; its Alt keys are on Option (⌥F7 searches). Quick
  search: just type a name. Options > Misc > Mac keyboard offers TC-only layouts instead (Ctrl on
  Control and Alt on Command, as on a PC keyboard, and others; applies at the next start);
  installations from before 1.3.0 keep the PC layout until changed there.
- **Look**: Configuration > Options > Colors chooses light, dark or the system's mode. Orthrus-FM
  has its own look, the same on every platform, with flat, rounded controls ("Rounded corners" sets the radius; 0 = Qt's Fusion
  style); "Separate colors for dark mode" keeps a second set of colors that applies whenever
  the system is dark; without it, one set of colors serves both modes and the page shows the
  colors as the current mode draws them: with "Invert the brightness" (the default) a color
  chosen in dark mode is shown as chosen there and inverted in light mode, and a color chosen in
  light mode is inverted in dark mode. Colors by file type take masks (`*.zip *.7z` or
  `*.zip;*.7z`, `*\` for folders; `,` and `=` are not allowed) or saved searches of Find Files
  (`>Name`), which color by size, date, age ("not older than", "older than") and attributes too. Options > Icons sets the icons (kind, size, extra space, marks on hidden
  files, menu icons, overlays), Options > Data Formats the size, date and time formats and the column
  widths (dragged widths are kept; with "adjust to the width" a dragged divider takes the room
  from the column right of it). Overlays (on the Icons page, or the command `cm_SwitchOverlayIcons`) are the link
  arrows on links and shortcuts and, on Windows, the overlay icons of Explorer extensions
  (version control, backup and sync tools), looked up in the background, and a cloud or a green
  check on the files of cloud storage folders (OneDrive, Dropbox, Google Drive): in the cloud
  only, or always kept on this device. Options > Font sets the fonts and the line spacing of the
  file lists (extra space between the lines; "Normal" keeps the usual height).
- **Languages**: English, German, French, Spanish, Hebrew, Japanese, Traditional and Simplified
  Chinese (Options > Language, from the next start).

### Settings

- Settings are INI files: `%APPDATA%\ericgur\OrthrusFM.ini` on Windows,
  `~/.config/ericgur/OrthrusFM.ini` on macOS and Linux.
- **Portable use**: an `OrthrusFM.ini` next to the program (create an empty one, e.g. in the
  unpacked zip on a USB stick) keeps all settings there; the start switch `/I=file.ini` (or
  `-I=file.ini` on macOS/Linux) names another file.
- **Moving settings to another computer**: Configuration > Export Settings writes colors, fonts,
  options, view modes, hotkeys and more into a file (window positions, paths, tabs and histories
  stay behind), Import Settings reads it on the other system, also on another platform. For
  scripts: `OrthrusFM --export-settings file.ini` and `OrthrusFM --import-settings file.ini`
  (`--settings-categories colors,options,...` or `all` chooses what; `--help` lists them).
  Settings files are UTF-8 with Unix (LF) line ends on every platform, also on Windows.
- **Coming from Total Commander**: Configuration > Import from Total Commander reads TC's
  wincmd.ini (on Windows the one TC uses is preselected) and takes over the chosen parts: options,
  colors and fonts (also the dark mode set), icons and data formats, custom columns, hotkeys, saved
  searches, hotlist, Start menu and user commands, associations, plugins, folder tabs and
  histories, and the FTP connections and options of the wcx_ftp.ini next to it (without passwords:
  Orthrus-FM asks for them on the first connect). `OrthrusFM --import-tc-settings wincmd.ini`
  does the same from a script.
- Options dialog: Configuration > Options opens the page shown last; the search field above the
  page list finds an option by its text (the matching options are shown blue and underlined), "Reset Page" restores the defaults of the shown page (after
  asking). On macOS, Options is Settings in the application menu, which also has Check for Updates.

## Features

- **Panels**: Brief, Full, Comments, Thumbnails and custom column views with automatic view modes
  (with their own colors, tab icon and auto-run commands); sorting, filters, natural sort, hidden
  files, colors by file type, extensions in their own column or directly after the name (the Ext column then still sorts); folder
  tabs with locking; directory tree; quick view; breadcrumbs, history and hotlist; directory sizes
  on Space or automatically for all shown subdirectories (Options > Operation).
- **Files**: copy/move/delete/pack/unpack in the background with queue and speed limit, overwrite and
  confirmation dialogs, trash, clipboard and drag and drop with other programs, link creation,
  attributes, owners (macOS, Linux) and timestamps (also in parts), checksums (CRC32, MD5, SHA1/2/3, BLAKE3; checked from
  files, the clipboard or names), split/combine, encode/decode (MIME, UUE, XXE, BinHex, yEnc), file
  comments that follow the files, print lists (marked entries, subdirectories to a depth, with a
  preview, font, margins, header and duplex).
- **Find files** with text search (also inside archives and Office documents), path masks
  (`dir1\**\dir2\*.dll`), list files, searches in the marked entries or the last results, a history
  of results, duplicates, saved searches and Everything (Windows: the Everything option and the
  ev:/ed: prefixes; directory sizes and the Alt+F10 tree can come from Everything too);
  **compare directories**, **synchronize directories** (with FTP), **compare files by content**:
  type into both files, copy differences across, align lines by hand, side by side or above each
  other, and save with backups.
- **Archives**: browse, unpack, test and pack ZIP, 7z, TAR (gz, bz2, xz, zst), RAR (read), ISO and
  many more through libarchive, with encrypted ZIP and archive encodings. The branch view
  (Ctrl+B, Ctrl+Shift+B) works inside archives too.
- **FTP, FTPS and SFTP** with saved connections in folders (passwords optionally encrypted with a
  master password), firewalls and proxies, commands after connecting, keep-alive, custom server
  types, retries, background transfers with auto-resume, a log file and download lists. Large
  files (in parts) and several files are transferred over up to 8 connections at the same time; if a
  server accepts fewer, the number is found out and kept in the connection details.
- **Multi-Rename Tool** laid out like Total Commander's, with placeholders, counters, search and
  replace, regular expressions, undo and saved settings; it opens with the values it had when it
  was last closed, and Alt+letter inserts the placeholders of its buttons (Alt+N `[N]`, Alt+C
  `[C]`, Alt+D `[YMD]`, ...; tooltips show the keys); "[=?] Plugin" opens TC's "Choose plugin
  property" dialog with a filter: file properties (path length, attributes, file type, version,
  8.3 name, ...) and content plugin fields;
  `[T4][YMD]_[hms]` names photos and
  videos after the time they were taken (EXIF of JPEG, HEIC, PNG, WebP, TIFF and raw files,
  recording time of MP4/MOV) and leaves files without one as they are.
- **Lister**: a window of its own with its own taskbar button and icon (on Windows also when the
  taskbar combines buttons), closed together with the main window; text (code pages, wrap, hex, binary) of files of any size, HTML and images, with
  search (whole words, regular expressions, hex), go to a position in percent and printing (with
  its own printer fonts and margins, or only the selected text). Source code and markup are
  colored (syntax highlighting) for the 93 languages of Notepad++ (C, C++, C#, Java, Python,
  JavaScript, HTML, XML, JSON, SQL, shell scripts, ...); the language comes from the file name or
  its first line, and the Language menu chooses another one or none. CSV files show each column in
  its own color. Markdown files open rendered (key M; 1 or 7 show the source), with pictures from
  the local disk, highlighted code and links that can be followed; Options > Edit/View turns both off.
  HTML files look as in a browser (without scripts); what they use from the web is loaded only with
  the Load button above the page, or always (Options > Edit/View).
- **Total Commander plugins**: packer (WCX), file system (WFX), Lister (WLX, Windows: in the
  Lister and the quick view, with printing, the next file in the same window, a Plugins menu and
  their preview pictures as thumbnails) and content (WDX) plugins through TC's plugin interface;
  content plugin fields show in columns, file tips, below thumbnails and in the overwrite
  dialog, and are searched, compared (Synchronize Directories, duplicates) and changed (Change
  Attributes, with saved settings).
- **Customization**: button bars, user commands, Start menu, main menu files (.mnu), redefined
  hotkeys, colors and fonts, eight languages, settings export/import, import of Total
  Commander's settings. Buttons and user commands can pass TC's parameters to commands, e.g.
  `cm_Copy /O1V T="d:\backup\" G` (copy without the dialog), `cm_Edit /T N="report.docx" G`
  (a new file from the Templates folder), `cm_MkDir /N="a|b|c" G`,
  `cm_MkDir /N="<[Y]-[M]-[D]" G` (a folder named after today's date). Placeholders such as `%P%N`
  work in the Parameters field and behind the program in the Command field. On macOS a button can
  start an application bundle (`.app`) with parameters (it runs `open -n <app> --args ...`), and
  its browse buttons offer to pick an application or a file inside one (program or icon).
- **Platform integration**: Explorer's context menu, network shares and drive labels on Windows;
  Control Panel, Printers and Network as panel folders (Commands > Control Panel, Printers,
  Network, or `\\` and the drive list), where Enter runs an item or opens a computer's shares;
  the NTFS permission, auditing and owner dialogs (`cm_EditPermissionInfo`, `cm_EditAuditInfo`,
  `cm_EditOwnerInfo` for buttons and hotkeys);
  Mac keyboard layouts and the menu bar on macOS; a desktop entry on Linux.

The complete list, compared with Total Commander, is in docs/TC_FEATURES.md;
the changes of each version in [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).

The Lister reads Markdown with [MD4C](https://github.com/mity/md4c), Copyright (c) 2016-2026 Martin
Mitáš, under the MIT license as well.

It shows HTML files with [litehtml](https://github.com/litehtml/litehtml) (slightly changed, see
`cmake/vcpkg-ports/litehtml`) under this license, and its parser
[Gumbo](https://github.com/google/gumbo-parser), Copyright 2010-2011 Google Inc., under the
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0):

```
Copyright (c) 2013, Yuri Kobets (tordex)
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:
    * Redistributions of source code must retain the above copyright
      notice, this list of conditions and the following disclaimer.
    * Redistributions in binary form must reproduce the above copyright
      notice, this list of conditions and the following disclaimer in the
      documentation and/or other materials provided with the distribution.
    * Neither the name of the <organization> nor the
      names of its contributors may be used to endorse or promote products
      derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

The Lister's syntax highlighting uses [Lexilla](https://www.scintilla.org/Lexilla.html) and the
keyword lists of [SciTE](https://www.scintilla.org/SciTE.html), under this license:

```
Copyright 1998-2021 by Neil Hodgson <neilh@scintilla.org>

All Rights Reserved

Permission to use, copy, modify, and distribute this software and its
documentation for any purpose and without fee is hereby granted,
provided that the above copyright notice appear in all copies and that
both that copyright notice and this permission notice appear in
supporting documentation.

NEIL HODGSON DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS
SOFTWARE, INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY
AND FITNESS, IN NO EVENT SHALL NEIL HODGSON BE LIABLE FOR ANY
SPECIAL, INDIRECT OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS,
WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE
OR PERFORMANCE OF THIS SOFTWARE.
```

Total Commander is a trademark of Christian Ghisler. Orthrus-FM is an independent project and is
not affiliated with or endorsed by Total Commander or its author.
