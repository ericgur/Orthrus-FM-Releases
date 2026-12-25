# Changelog

What each version of Orthrus-FM brought, newest first. Not every version is released on its own: the
notes of a [release](https://github.com/ericgur/Orthrus-FM-Releases/releases) list all versions since the previous release.

## 1.8.0 (2026-12-25): several connections for FTP and SFTP transfers
- **Large files are downloaded in several parts at the same time, and several files are transferred
  at the same time**, downloads as well as uploads, without asking. Servers that limit the speed of each
  connection become several times faster. This holds for copying, moving, download lists, background
  transfers and synchronizing directories. The progress window shows how many connections are in use, and a
  speed limit applies to all of them together.
- **At most 8 connections**, to one server and to all servers together. If a server accepts
  fewer, the program notices, keeps its number in the saved connection and does not try more again.
  **Connection Details** has the new field **Maximum connections**: 1 turns the
  parallel transfers of a server off, "automatic" finds the number out again. A panel or an operation that
  has no connection yet always gets one, and transfers with several give one back for it.
- **A single large file is uploaded in parts (from 32 MB) if the server can do it.** This is tried
  out once per server with a small file (`.orthrus-test-...`, deleted at once). Many FTP servers lock
  a file while it is written: there a single file goes over one connection as before, and only
  several files go at the same time.
- A download has the name `<name>.orthrus-part` until it is complete, so an unfinished file
  is not mistaken for a complete one, and an existing file is only replaced by a complete one. After a
  cancelled download the part from the beginning is kept under the real name, for **Resume**
  (unless it was to replace an existing file).
- Synchronizing asks an FTP server for the times of uploaded files once per directory, not once per file.

## 1.7.0 (2026-12-25): HTML files look as in a browser
- **The Lister and the quick view show HTML files as a browser does**: with their style sheets,
  colors, fonts, columns, floating and hidden parts, background pictures, inline drawings (SVG) and forms.
  Pages in Hebrew and Arabic run from right to left, tables and mixed text included. Before, only simple
  formatting was shown, in the colors and the fixed width font of the Lister. Pages keep their
  own colors (black on white unless they say otherwise) in the dark mode, too.
- **Style sheets and pictures on the web are loaded only if you want it**: looking at a file does not
  tell any server about it. When a page uses them, a bar above it names the servers and has a
  **Load** button. **Options > Edit/View** can load them without asking (off by default). Files on the
  local disk (as saved by "Save page as, complete") are used right away.
- The character set a page names (e.g. `windows-1255`) is recognized. Text is selected letter by letter,
  links to local files open in the same Lister, links to a place in the page scroll, Tab and Enter
  follow links, and the zoom scales pictures as well.
- Printing uses the page's own layout and its rules for paper, and does not cut lines at the end of
  a sheet.
- Scripts never run, so a page that builds its contents with JavaScript stays incomplete. Fonts from
  the web, videos and animations are not shown. A page that would take longer than 10 seconds to be laid
  out is shown as plain text.

## 1.6.0 (2026-12-25): rendered Markdown and colored CSV columns in the Lister
- **Markdown files open rendered** in the Lister and the quick view, as in the preview of VS Code:
  headings, lists and task lists, tables, quotes, GitHub's alerts and footnotes, pictures, and code
  blocks with syntax highlighting, in light and dark colors. HTML in the text works as well. **M** (Options >
  Markdown) switches any text to this mode, **1** or **7** show the source. Links to headings
  scroll, links to local files open them in the same Lister, web links open the browser. Search, copy, zoom
  and printing work as in the other modes. Pictures are read from the local disk only: a picture on
  the web is shown as a link with its description. Files over 1 MB open as text. Math formulas and
  diagrams (Mermaid) are not drawn.
- **Every column of a CSV file has its own color**, as the VS Code extension Rainbow CSV shows
  them (`.csv`, `.tsv`, `.psv`). The separator (comma, semicolon, tab or `|`) is found
  automatically, also from Excel's `sep=;` line; quoted fields may hold separators and line breaks. Files of any
  size are colored. Language > CSV colors other files, None turns the colors off.
- Both are on by default; **Options > Edit/View** has a switch for each.

## 1.5.1 (2026-12-25): copies and updates with a dead network drive
- **A running copy no longer hangs when its network drive dies.** The progress window and the
  background transfer manager say after about 6 seconds that the drive is not responding, and the
  copy goes on when the drive is back. **Cancel** ends it within a few seconds, also while the
  drive is gone; before, neither the operation nor the program could be ended. The same holds for
  moving, deleting, packing and unpacking.
- **Updates on Windows no longer wait for mapped network drives that are not connected.** With such
  a drive, PowerShell needs about 20 seconds to start: the installer does not wait any more for its
  command that adds the Microsoft Defender exclusion, and the portable version unpacks an update
  itself.
- **The program closes at once with a dead network drive**; an update waits for that, too. Directory
  trees that are not shown no longer read the drives, at the start either.

## 1.5.0 (2026-12-23): retry, parent directory or abort
- **A dialog for network drives that do not respond**: after the 5 seconds a dialog says that the
  directory cannot be reached and offers **Retry** (waits another 5 seconds), **Parent Directory**
  (not available at the top of a drive) and **Abort** (also Esc). After Abort the panel stays where
  it is; if it shows the drive that does not respond, it goes to the root directory of the system
  drive, as 1.4.1 did without asking. The dialog also comes for `cd`, typed paths, tabs and directories
  of the last session, and paths given at the start of the program. With both panels on the drive,
  each is asked about in turn.
- **Translations**: French, Spanish and Simplified Chinese now use one word for "directory" and
  "parent directory" everywhere.

## 1.4.1 (2026-12-23): network drives that do not respond
- **A network drive that stops responding no longer blocks the program.** A panel that shows it
  waits 5 seconds, then goes to the root directory of the system drive (`C:\`, or `/` on macOS and
  Linux) with a message. Opening such a drive from another directory gives the message after
  5 seconds and the panel stays where it is. Large directories of slow drives that do respond are
  still listed completely, however long that takes.
- The start of the program, the drive buttons and the drive menu do not wait for such drives
  either: tabs and directories of the last session on them are checked in the background. The
  drives stay in the list, so choosing one tries again.
- Network drives have the system's network drive icon on Windows too, as on macOS and Linux
  (reading a drive's own icon could block).
- **F2 Queue after drag and drop**: the button in the copy/move dialog of a drop was ignored and
  the job ran in the foreground; it now goes to the background transfer manager.
- **F2 Queue for local copies next to a server**: also ignored when the other panel showed a server
  and a local target directory was typed.

## 1.4.0 (2026-12-23): archives in the background queue
- **F2 Queue for archives**: the Pack dialog (Alt+F5, F5 into an archive) and the Unpack dialog
  (Alt+F9, F5 out of an archive) have the "F2 Queue" button of the copy dialog. It hands the job to
  the background transfer manager, which runs it after the transfers already waiting there, with its
  pause and speed limit. The packer options (test after packing, date of the newest file, keep
  damaged files) apply there too, and the panels are read again when the job has ended.
- **Queued copies take the comments along** (descript.ion), as copies in the foreground do.
- **Copied text reaches other Macs (macOS)**: file names and paths (and any other plain text)
  copied in Orthrus-FM are now written to the clipboard at once. Before, the clipboard held only a
  promise to deliver the text on request, which local programs could paste, but Screen Sharing and
  Apple Remote Desktop did not carry to the other Mac.

## 1.3.0 (2026-12-22): the standard macOS keys
- **macOS key scheme**: a new choice in Options > Misc > Mac keyboard, "macOS standard", and the
  default of new installations on macOS. Command (⌘) takes Total Commander's Ctrl keys, so ⌘C,
  ⌘X, ⌘V, ⌘A, ⌘T, ⌘W, ⌘R, ⌘D (hotlist) and ⌘U work as Mac users expect; TC's Alt keys are on
  Option (⌥): ⌥F7, ⌥←, ⌥Enter...
- **The Finder's and Safari's keys** win where they mean something else than TC's key, which then
  stays on the Control key: ⌘↑ parent folder, ⌘↓ / ⌘O open, ⌘⇧↓ open the folder in a new tab
  (TC's Ctrl+Up), ⌘⇧[ / ⌘⇧] previous / next tab, ⌘F search (FTP Connect moves to ⌘K, the
  Finder's "Connect to Server"), ⌘⌫ move to the trash, ⌘⌥⌫ delete immediately, ⌘⇧N new folder,
  ⌘I properties, ⌘Y view in the Lister (Quick Look), ⌘⇧P quick view panel, ⌘M minimize, ⌘Q quit,
  ⌘⇧. hidden files, ⌘⇧G edit the path ("Go to Folder"), ⌘⌥C copy the full names, ⌘⌥V move the
  files on the clipboard here, ⌘P print, ⌘1 / ⌘2 / ⌘3 thumbnails / detailed / brief view,
  ⌘⇧H / ⌘⇧D / ⌘⇧O home, desktop, documents. ⌘Z is left free.
- **TC's Ctrl keys also on Control (⌃)**: ⌃C, ⌃Q (quick view), ⌃M (multi-rename), ⌃P (path to
  the command line), ⌃Tab (next tab), ⌃Z (comment)..., where they sit on a PC keyboard. Keys macOS
  keeps for itself are never used (⌘Tab, ⌘Space, ⌃Space, ⌃ arrows, ⌘⇧3/4/5, ⌘H, ⌘⇧Q, ⌃F1-⌃F8);
  TC keys that would land there keep their other key (⌘← / ⌘→ for Ctrl+Left/Right).
- **Text fields** (command line, path, quick search, dialogs): the Control key keeps the Mac's text
  keys there (⌃A, ⌃E, ⌃B, ⌃F, ⌃D, ⌃H, ⌃K, ⌃Y, ⌃T) and ⌘⌫ deletes to the start of the line, never
  files; TC's command-line keys are on Command (⌘E previous command, ⌘Y clear, ⌘K delete to the
  end).
- **Lister and Compare**: ⌘W closes, ⌘G / ⌘⇧G find next / previous (all Mac keyboard layouts).
- **Quick search by typing letters**, as in the Finder, is the default of new installations on
  macOS.
- Existing installations keep their keys (the PC layout unless another one was chosen) and their
  quick search mode; the scheme is one choice away in Options > Misc.
- New commands on all platforms: om_PasteMove ("Move Here": the files on the clipboard are moved,
  also when they were copied), om_OpenHome and om_OpenDocuments (Commands menu).
- Configuration > Options > Misc > Redefine hotkeys shows the keys of the platform as defaults
  (before, TC's Alt keys were shown as Alt there, also where a Mac keyboard layout moved them).

## 1.2.3 (2026-12-21): macOS buttons for applications
- **Placeholders in the Command field**: parameters written behind the program in a button's,
  user command's or Start menu item's Command field (`script.sh %P%N %T`) are now replaced like
  those of the Parameters field; before, the program received "%P" and "%N" as they were (all
  platforms).
- **Application bundles get their parameters (macOS)**: a button whose program is an `.app` bundle
  ignored its parameters. With parameters it now starts the application with
  `open -n <app> --args <parameters>`, so they also arrive when the application is already open
  (which would not see them otherwise); files dropped onto such a button are opened as its
  documents. Without parameters the application is opened (or brought to the front) as before.
- **Browse into bundles (macOS)**: the "..." buttons of the Command and Icon file fields open a
  menu. "Choose Application..." / "Choose Icon File..." pick an application bundle as a whole (the
  icon file type filter now includes `.app`, which was hidden before); "Choose File Inside
  Application..." / "Choose Icon Inside Application..." show bundles as folders, so a double-click
  enters them to pick the program in `Contents/MacOS` or an `.icns` icon in `Contents/Resources`
  (the icon browser starts there for an application's command).
- **Icons of applications (macOS)**: choosing an application bundle, or a program inside one, fills
  the Icon file field with the bundle (unless it holds an icon of your own), and a program inside a
  bundle shows the application's icon on its button when no icon is set.
- **Options icon (macOS)**: the Options button (cm_Config) shows the cog wheel of the system's
  settings.

## 1.2.2 (2026-12-21): security review of the inputs
A review of everything that reaches the program from outside: archives, FTP/SFTP servers, the
update check, file names passed to commands, the command line and the helper with administrator
rights. Fixed:
- **Archives with symbolic links (macOS, Linux)**: links are now created after all other entries
  of an archive, and no entry is written through a link that the same unpack job created. Before,
  a link "lnk -> ~/.ssh" in one archive and "lnk/authorized_keys" in the next archive of one Alt+F9
  could write outside the target folder (also "Lnk" beside "lnk/file" on a case-insensitive
  volume). Such entries are reported as errors.
- **Hostile FTP/SFTP servers**: listed names such as "../../x" (or "..\x" on Windows) no longer
  appear in the panel, so downloading a folder cannot write outside the target.
- **SFTP host keys**: connections opened by typing a URL (`cd sftp://host`) instead of through the
  connection dialog did not check the server's key at all; they now use the same `known_hosts` file
  (new hosts are remembered, changed keys refused).
- **Helper with administrator rights**: it accepts only the program that started it (checked
  through the connection's process id), not any program of the user that read its session file
  while the password prompt was open; the session token is compared in constant time.
- **File names in commands**: user commands, buttons and the Start menu put names in quotes when
  `cmd.exe` would read them as commands or separators (`Tom&Jerry.txt` used to start "Jerry.txt"
  when the command was a batch file). On macOS and Linux a double quote in a name no longer ends
  the argument (a file named `x" -c "cmd` reached the program as several arguments), and
  Ctrl+Enter / Ctrl+P put names like `$(cmd)` into the command line in single quotes, so the shell
  does not run them.
- **Update check**: the release's version may only be a plain version (it names a folder that is
  emptied before the download) and packages are downloaded only over https. The Windows update
  also works when the temporary folder's path contains an apostrophe.
- Tests: the FTP active-mode test picks ports Windows has not reserved (Hyper-V and WSL reserve
  ranges where binding fails), so it no longer fails now and then.

## 1.2.1 (2026-12-18): attributes in the trash
- **The trash panel shows attributes**: the entries of the trash's top level had empty
  attribute columns (permissions on macOS and Linux, "rahs" on Windows); they now show those of
  the trashed files and folders. Size, name and the deletion time are unchanged.

## 1.2.0 (2026-12-17): macOS trash, network volumes, stable signature
- **F8 on a network volume** (SMB, NFS, AFP or WebDAV shares on macOS; network drives and
  `\\server\share` paths on Windows): these volumes have no trash. macOS refused with "unknown
  error 3328"; now the confirmation says that the deletion is permanent ("This volume has no
  trash: the deletion cannot be undone.") and F8 deletes, as Shift+F8, without a second question.
  If a selection is partly on such a volume (search results), the question names how many
  entries will be deleted permanently.
- **The trash on macOS**: the drive list and Commands > Trash (`cm_OpenRecycled`) show it as a
  panel, as on Windows and Linux: ~/.Trash and the trashes of the other mounted volumes. F5
  copies out, F8 deletes for good, the column shows the deletion time, and Restore from Trash
  (`om_RestoreFromTrash`) moves entries back where the Finder's Put Back would: the original
  folder comes from the trash's .DS_Store file. Entries without one cannot be restored and say so.
  Reading the trash needs Full Disk Access; without it the panel says so.
- **Permissions after updates (macOS)**: the app is signed with a self-signed certificate instead
  of ad-hoc, so every version has the same identity and macOS keeps Full Disk Access and the
  folder permissions (Documents, Downloads, Music, ...) after an update. After updating from an
  older version they are asked for once more. Builders: `bash tools/macos_codesign.sh setup` creates
  the certificate on the build Mac; without it the install step signs ad-hoc as before.
- **Command line options without a window**: `--help`, `--version`, `--export-settings`,
  `--import-settings`, `--import-tc-settings` and command lines with errors no longer create a
  GUI application, so on macOS no second, bouncing Dock icon appears (and stays) when the program
  is run from a terminal.

## 1.1.0 (2026-12-17): syntax highlighting in the Lister
- **The Lister colors source code and markup**: keywords, types, strings, numbers, comments,
  preprocessor lines, tags and attributes have colors of their own in the text view (F3, the quick
  view and the Lister window), for the 93 languages and file formats of Notepad++: C, C++, C#,
  Java, Python, JavaScript, TypeScript, HTML (with embedded scripts and styles), XML, JSON, CSS,
  PHP, SQL, shell and batch scripts, PowerShell, Perl, Ruby, Rust, Go, Swift, Visual Basic,
  Pascal, Fortran, assembler, Makefile, CMake, INI and registry files, diff/patch, YAML, TOML,
  LaTeX, Lua, R, Markdown and many more. Like Notepad++ it uses Lexilla, the lexer library of
  Scintilla, with SciTE's keyword lists.
- The language comes from the file name (extensions, and names like `Makefile`,
  `CMakeLists.txt`, `.bashrc`), else from the first line (`#!/usr/bin/env python`,
  `<?xml ...?>`). `.txt` and `.log` files stay plain text.
- **Language menu** in the Lister window: Automatic, None (Plain Text), or any language from the
  alphabetical submenus. The choice holds for the file shown; the next file chooses again. A
  language chosen in the hex, binary or HTML view switches to the text view. The status bar shows
  the language.
- Colors for light and dark backgrounds; they follow the Lister's background color.
- Option: Configuration > Options > Edit/View, Lister: "Highlight the syntax of source code and
  markup" (on by default; a language chosen in the menu still applies when it is off).
- Files of up to 4 million characters are highlighted; only the visible part of the text is
  colored, so scrolling stays smooth. Larger files are shown as before.
- Translations: texts added since 0.67.0 (line spacing, 8.3 names, plugin fields of the
  Multi-Rename Tool, an unreachable link target) were shown in English in every language; they
  are translated now.

## 1.0.1 (2026-12-16): cd to a file or a missing folder
- **cd with the path of a file** (e.g. `cd C:\GitHub\Orthrus-FM\issues.txt`) gave an error,
  because the file was taken for an archive. Like Total Commander, cd now goes to the file's folder
  and puts the cursor on the file. A path that does not exist goes to its nearest existing parent
  folder instead of giving an error; only a path of which nothing exists (e.g. a missing drive)
  still does. Archives (zip, 7z, ...) and folders inside them are entered as before. The same
  applies to cd in buttons, the hotlist and user commands.

## 1.0.0 (2026-12-16): feature match with Total Commander
- **Orthrus-FM 1.0.0**: every row of the feature inventory (docs/TC_FEATURES.md) is done, apart
  from the features that are out of scope (obsolete or DOS-only ones) and those that exist on
  Windows only. This version has the features and fixes of 0.71.1 and nothing new: the version
  number says that the goal of the 0.x series, feature match with Total Commander, is reached.
- From now on feature steps raise the minor version (1.1.0, 1.2.0, ...) and fix steps the patch
  version (1.0.1, ...).
- Building on macOS after an Xcode update: `build.sh` and `package.sh` start a build tree over
  when the macOS SDK it was configured with is gone (as they already did for a removed Qt),
  instead of failing with "includes non-existent path".

## 0.71.1 (2026-12-13): symbolic links to directories that were unreachable
- **Enter on a symbolic link checks where it leads at that moment** (macOS, Linux): a link to a
  folder that could not be reached when the panel was read (a network volume mounted for root
  only, a volume not mounted yet) was listed as a file and kept that until Ctrl+R. Enter then did
  nothing while the target was unreachable, and handed the "file" to the system once it could be
  reached, so macOS opened the folder in Finder. Enter now follows the link again (one stat call,
  only for links listed as files) and opens the folder in the panel; an unreachable target gives
  a message with the reason (e.g. "Permission denied") instead of nothing.

## 0.71.0 (2026-12-11): FTP connections from Total Commander
- **Import from Total Commander also takes the FTP connections**: the category "FTP/SFTP
  connections" reads the wcx_ftp.ini next to the wincmd.ini (or in TC's program folder) and stores
  everything in Orthrus-FM's own settings file: the saved connections with their folders (TC's
  `Folder\Site` names become `Folder|Site`; empty folders too), host and port, TLS (TC's
  `ftpes://`, `ftpis://` and `ftps://` hosts and SpecialFlags), user (none for anonymous ones),
  remote and local directory, passive mode, firewall use, "Send commands", the keep-alive command,
  the server type, and the user-defined server types. The FTP options come along: retries, wait
  delay, auto-resume, log file, transfer mode, "show hidden files", the panel new connections open
  in, the port range of active mode, passive mode of new connections, certificate checks and the
  firewall (USER user@host, USER user@fwuser@host, SOCKS4, SOCKS5, HTTP CONNECT).
- **Passwords are not imported**, neither TC's scrambled ones nor those under its master password:
  Orthrus-FM asks for them when connecting, and can save them then. A connection whose name
  Orthrus-FM already has is replaced but keeps the password saved in Orthrus-FM. Connections to
  file system plugins or local folders (TC 11.50) and web addresses are left out.

## 0.70.1 (2026-12-11): Lister taskbar button and icon, wrong ZIP passwords
- **The Lister's own taskbar button also on a taskbar that combines buttons** (Windows): with
  "Combine taskbar buttons" set to "Always" (the Windows 11 default), Windows put the Lister
  windows of 0.67.0 under the main window's button. Lister windows now form a taskbar group of
  their own (an application id of their own), so they get a button next to Orthrus-FM's. That
  button cannot be pinned (pin the main program instead).
- **Lister icon**: Lister windows have an icon of their own (a text page under a magnifying glass,
  on a teal tile), so their taskbar button and title bar are told apart from the main window's.
- **Wrong ZIP passwords are asked again**: ZIP's traditional encryption checks a password against
  one byte only, so about one wrong password in 256 passed the check, and unpacking then failed
  with "ZIP decompression failed" instead of asking for the password again. Orthrus-FM now reads
  the file again and asks for the password once more (F5, F3/Enter on a file in an archive, test).
- `tools/wsl_test.sh` reported success when a Linux test failed: it now returns the test result.

## 0.70.0 (2026-12-10): branch view in archives, Multi-Rename keys, last settings and file properties
- **Branch view inside archives**: Ctrl+B (`cm_DirBranch`) and Ctrl+Shift+B (`cm_DirBranchSel`)
  now work in an archive shown in the panel, as in TC: all files of the archive directory and its
  subdirectories (or of the marked directories, plus the marked files) in one list, named with
  their path below the shown directory. Archives stored inside the archive are listed as files.
  F3, Enter, F5 (unpack; with "Unpack path names" the subdirectories below the shown directory go
  along, otherwise the files land side by side), F8 (delete from the archive; the list drops the
  entry) and Alt+Enter work from the list; Ctrl+B again goes to the directory of the file under
  the cursor. Before, both commands were refused inside archives.
- **Multi-Rename Tool: Alt+letter inserts placeholders** of the buttons into the mask field with
  the cursor (the name mask when neither has it): Alt+N `[N]`, Alt+D `[YMD]`, Alt+G the range
  (`[N1-]`, in the extension field `[E1-]`), Alt+T `[hms]`, Alt+C `[C]`, Alt+E `[E]`; Alt+P opens
  the plugin fields. The buttons' tooltips and the "?" help show the keys. Close lost its Alt+C
  (Esc closes); Start! (Alt+S), Undo (Alt+U) and Result List (Alt+R) keep theirs. On macOS the
  keys follow the Mac keyboard option (Command+letter by default); Command+C still copies a
  selected text there.
- **Multi-Rename Tool remembers its values**: the masks, search and replace with its switches,
  upper/lowercase and the counter are kept when the tool closes (Esc, Close, the window's close
  button, or after Start!), also across restarts, and the tool opens with them, as TC starts with
  the last used settings. F2 > `<Default>` resets them; loaded or edited names are not kept.
- **"Choose plugin property" dialog** as in TC, opened by the Multi-Rename Tool's "[=?] Plugin"
  button (Alt+P) and wherever a field is inserted (custom columns, Find Files "same plugin
  fields", Change attributes, thumbnail captions, fields by file type): the plugins on the left
  ("All plugins", "tc" with the properties of the files themselves, then the content plugins),
  their properties with type icons on the right (units below a property), and a filter that
  also takes what is typed in the lists. Beside the filter it shows the selected property's
  value for the file under the cursor (in the Multi-Rename Tool: the file under the cursor of its
  list). Dates, times and sizes offer TC's units: `<default>` (the formats of Options > Data
  formats), dates `YMD hms`, `Y-M-D h-m-s`, `D.M.Y h.m.s`, `M-D-Y h-m-s`, `YMD`, `Y-M-D`,
  `D.M.Y`, `D-M-Y`, `M-D-Y`, `Y`, `M`, `D`, times `hms`, `h.m.s`, `h.m`, `a.m.sP`, `h`, `m`, `s`,
  sizes `bytes`, `kbytes`, `Mbytes`, `Gbytes` and the dynamic `bkM`, `bkM2`, `bkMG`, `bkMG2`,
  `bkMG3`, `bkMGT`, `bkMGT2`, `bkMGT3` (as TC's size display styles). A date or time without a
  unit now follows the options also with a 12 hour clock (it lost "PM" before). Enter or a
  double click inserts the property. Before,
  the Multi-Rename Tool only offered installed content plugins (nothing without any), and the
  other places showed long menus with entries like "tc.name - Name without extension".
- **More file properties**: the built-in "tc" fields, now in TC's order, gained TC's missing
  ones (in all the places above): `[=tc.path length]`,
  `[=tc.attributestr]`, `[=tc.file type]` (the system's type name), the attribute flags
  `archive`, `read only`, `hidden`, `system`, `compressed`, `encrypted`, `sparse`, `offline`,
  `reparse point`, `directory` (Yes/No), `versionstring` / `versionnr` (version resource),
  `dosname` (8.3 name), `Random number` and the download marks `ZoneId`, `HostUrl`,
  `ReferrerUrl`. Field names work with or without TC's spaces (`path length`, `pathlength`).
  Windows-only fields (version, 8.3 name, download marks and the Windows attributes) are empty
  on macOS and Linux.

## 0.69.0 (2026-12-10): one look
- **The native look is gone**: Orthrus-FM always uses its own look (the Orthrus theme, the default
  since 0.53.2), the same on every platform, in light and dark. The "Theme" choice in Options >
  Colors is removed; light, dark or the system's mode and the rounded corners stay. A settings
  file that chose the native look shows the Orthrus look, and the old setting is dropped when the
  settings are saved.

## 0.68.0 (2026-12-10): 8.3 names lowercase, Enter in the quick filter, editor "%1"
- **Show old 8.3 filenames lowercase** (Windows): Options > Display > File display, TC's option
  of the same name (`Small83names`, also taken over by the TC settings import) and command
  `cm_Switch83Names`. All uppercase names of up to 8 characters with an extension of up to 3 are
  shown lowercase except the first letter: `TEST.TXT` as `Test.txt`, `README` as `Readme`. The
  files keep their names; only the display changes.
- **Enter in the quick search** opens the entry under the cursor (enters a directory, opens a
  file) also when the quick filter is on; before, it only closed the search box. Esc is unchanged.
- **Editor commands with "%1"**: an editor configured the TC way, e.g.
  `"C:\Program Files\...\uedit64.exe" "%1"` (as the TC settings import takes it over), gets the
  file in place of `%1`, one editor per file. Before, `%1` was passed literally and the file
  appended, so F4 and Shift+F4 opened (and the editor created) a file named `%1`. The external
  viewer (F3) understands `%1` the same way, and a program path with spaces typed without quotes.

## 0.67.0 (2026-12-10): Lister on the taskbar, line spacing, [..]
- **Lister windows have their own taskbar button** (Windows, Linux), as in Total Commander: F3
  and the separate quick view open windows of their own instead of windows owned by the main
  window. They no longer stay above the main window, and they still close when Orthrus-FM ends.
- **Line spacing of the file lists**: Options > Font > "Line spacing" adds up to 20 pixels between
  the lines of the file lists ("Normal", the default, keeps the usual height).
- **[..]**: with "Show square brackets around directory names" the parent entry is shown as
  `[..]`, as in TC.
- **Vertical button bar**: its context menu offers the panel splits 20/80 ... 80/20, like the
  menu of the separator it sits in.
- **Path header buttons**: in the active panel, the drive, hotlist and history buttons light up in
  a shade of the header color (the yellow of light mode) when the mouse is over them, instead of
  the style's gray.
- **Options search**: matching options are blue (darker in light mode, lighter in dark mode) and
  underlined instead of bold.

## 0.66.0 (2026-12-10): As administrator / as root
- **"As Administrator" in failed operations** (macOS and Linux: "As Root"), like Total Commander's
  button of the same name. When copying, moving or deleting fails for lack of rights (a file or
  folder that cannot be written, created, removed or read), the error dialog offers to repeat the
  step with full rights. After the system's password prompt (UAC on Windows, the administrator
  prompt on macOS, pkexec on Linux) a helper without windows does it, and the rest of the
  operation too; the password is asked once per session, and the helper ends with Orthrus-FM.
  The window itself never runs as root, so this also works on macOS, where programs with windows
  cannot run as root.
- **F7 (Create directory)**: a folder that cannot be created offers the same.
- Files and folders the helper creates belong to the owner of the folder they are created in
  (macOS, Linux), so copies into your own folders stay yours; a replaced file keeps its owner.
- Deleting to the trash offers it on Windows (the recycle bin); on macOS and Linux root's trash is
  not yours, so there it is offered when deleting permanently (Shift+F8).
- Copying a folder whose contents cannot be read now reports the error (it used to copy the
  folder empty); "As Administrator" then reads it with full rights.

## 0.65.1 (2026-12-09): release builds link the release libarchive
- **Build**: in the CMake build tree (`configure.bat` / `configure.sh`, Ninja Multi-Config), the
  Release and RelWithDebInfo configurations linked vcpkg's debug build of libarchive (without
  optimizations), because vcpkg's toolchain searches its debug folder first when no single build
  type is set. Each configuration now links its own build of every library. The packages
  (`package.bat`, `package.sh`, single Release builds) and the Visual Studio solution were not
  affected.

## 0.65.0 (2026-12-09): Everything complete, automatic directory sizes
- **Find Files: "Everything" option** (Windows). With it, the directories on drives are searched
  with the program "Everything" (voidtools.com): the name patterns of the mask go into its query
  when its syntax finds at least the same names, and every result is still checked against all
  criteria (mask with paths and exclusions, depth, size, date, attributes, text, plugins). Other
  places (list files, network shares) are searched as usual, and so is a search with "Search
  archives". Everything is started when it is not running (Options > Operation > Program, TC's
  `Everything=`; otherwise Everything.exe next to Orthrus-FM or the installed one). Saved searches
  keep the option. Large result sets arrive in pages. `ev:` and `ed:` start Everything too, and
  `ed:` keeps only results inside the start directories.
- **Directory sizes from Everything** (Windows, Options > Operation, TC's `Everythingforsize`): Space and
  Alt+Shift+Enter ask Everything once for the sizes of the subfolders, when it indexes folder sizes
  (its option "Index folder size"). Folders it has no size for are counted as before.
- **Automatic directory sizes** (Options > Operation > Directory sizes, TC's `GetDirSize`): the sizes
  of all shown subdirectories, on local drives, also on network drives, or (Windows) only the
  sizes Everything knows. Esc stops the counting.
- **Directory tree (Alt+F10)**: TC's quick search field. Typed letters move to the next directory
  starting with them (wildcards * and ?), Ctrl+Enter or Ctrl+Down go to the next match, Ctrl+Up
  to the previous one, and Backspace and Esc edit the search. On Windows the switch "Load the tree with
  Everything" (default from Options, TC's `EverythingForTree`) loads the whole drive at once. The
  quick search then also finds directories in branches that were never opened.
- **Options > Operation > "Everything"**: the Find Files option hidden, off or on when Everything is
  available (TC's `UseEverything` -1/0/1), sizes, tree, program and instance name (TC's
  `UseEverythingInstance`, for Everything started with `-instance "name"`). The import from Total
  Commander takes all of these, and `GetDirSize`.
- **Safer program icons** (Windows): the icons of programs, icon files, button bar programs and
  the overwrite dialog are read from the files as data. The file's code never runs, its libraries
  are not loaded, and the shell's icon handlers are not asked. Shortcuts (.lnk, .url) show the
  icon they name only when it lies on a local drive, so that a shortcut whose icon is on another
  computer no longer makes Orthrus-FM connect there. Shortcuts to folders show the folder icon,
  .msc and .ani files the icon of their type. The Brief view no longer reads the icons of all entries of a
  directory to lay them out: only entries on screen are asked for their icons.

## 0.64.0 (2026-12-09): size units, quick search and Esc like TC
- **Size units: KB, MB, GB of 1024 bytes by default**, as Windows Explorer and Total Commander
  show them. Options > Data Formats > Size units (moved there from Misc, below "Headers and
  footers") also offers kB, MB, GB of 1000 bytes (as drives are labeled, macOS) and KiB, MiB,
  GiB of 1024 bytes. A choice saved before stays; the import from TC takes TC's setting.
- **Quick search**: each typed letter moves the cursor to the first matching name from the top
  (it used to look on from the cursor). **Esc only closes the search box**: the cursor and a
  quick filter stay, like after Enter but without opening anything; a second Esc in the list
  removes the filter.
- **Esc in a file list clears the command line**, as in TC.
- **Column headers**: all captions are left-aligned (Size was right-aligned), and the sort mark
  is drawn before the caption instead of above its middle.
- **Options > Colors**: the table of colors by file type shows the rules on the file lists'
  Background and Background 2 colors of the set being edited, as the panels will show them.
- **Reset Page** in the Options dialog asks first.
- **Import from Total Commander: colors are no longer inverted in dark mode.** The option
  "Invert the brightness of custom colors in dark mode" stayed on after the import, so a TC color
  set with a black background turned white in dark mode, and colors by file type without a dark
  color of their own changed too. The import now turns the option off, as TC never inverts.

## 0.63.3 (2026-12-08): libproxy bundled in the Linux package
- **The portable Linux package brings libproxy** (Qt's lookup of the system's proxy settings)
  with its backend and the libraries that needs (libcurl, GnuTLS, OpenSSL, LDAP, Kerberos,
  libssh2, duktape). They came from the system before, which not every distribution installs.

## 0.63.2 (2026-12-08): color rule masks edited in the settings file
- **Masks typed into the settings file with `;` between the patterns are kept whole.** Qt reads
  a `;` outside quotes in an INI file as the start of a comment, so `ruleMasks=*.zip;*.rar;...`
  was read as `*.zip` alone, and the next time any setting was saved that short value was
  written back: most of the line was lost. On start the line is now read with its semicolons
  and saved with spaces, before anything else is written.

## 0.63.1 (2026-12-08): color rule masks, Alt+letters in the search box
- **Colors by file type: patterns may be separated by semicolons** as in Total Commander
  (`*.zip;*.7z`), besides spaces. Masks are saved with spaces. Rules imported from Total
  Commander with semicolons color their files now (they matched nothing before), and rules
  written by hand with semicolons are read the same way.
- **The mask of a color rule refuses `,` and `=`**: they cannot be typed or pasted, the dialog
  names them, and OK stays disabled for the mask of an older rule that has them until it is
  corrected.
- **Windows: Alt+letters keep searching while the quick search box is open** (Options > Quick
  Search "Alt+Letters"). A second Alt+letter that is also a menu's mnemonic (Alt+H: Help) opened
  that menu instead. Keys of commands keep their commands, and the menu is still reached with
  F10 (or Alt alone), as in Total Commander.

## 0.63.0 (2026-12-07): NTFS permissions, auditing and owner
- **The three NTFS security commands open their own dialogs** on Windows, as in Total Commander
  (they all opened the Security page of the properties before):
  - **Permissions** (`cm_EditPermissionInfo`): Explorer's Security page of the entry under the
    cursor, with its Advanced button (owner, permissions, auditing).
  - **Auditing** (`cm_EditAuditInfo`): the auditing entries of the entry. Reading them needs
    administrator rights (Restart as Administrator).
  - **Owner** (`cm_EditOwnerInfo`): the advanced security settings with the owner and its
    "Change" link, to take ownership.
  - On `..` they show the security of the current directory; the panel is read again afterwards.
    In archives, on servers and in other virtual folders a message says that NTFS security
    belongs to files of the file system.

## 0.62.0 (2026-12-07): Control Panel, Printers and Network in the panel
- **Control Panel, Printers and Network are panel folders** on Windows, as in Total Commander
  (Commands > Control Panel, Printers, Network; `cm_OpenControls`, `cm_OpenPrinters`,
  `cm_OpenNetwork`). They opened in Explorer before.
  - The items have the shell's icons. Enter runs a Control Panel item or opens a printer's
    queue. A computer of the network opens its shares in the panel, and going up from them
    returns to Network.
  - The context menu is the shell's (e.g. "Set as default printer", "Printing preferences"),
    with Orthrus-FM's menu as a submenu. Alt+Enter shows the shell's properties of the item, or
    of the folder on `..`. The folder is listed again after a command of the menu.
  - Two backslashes (`\\`, typed as a path, in `cd \\` or as a start parameter) and the new
    "Network" entry of the drive list open the network neighborhood. The start parameters
    `shell:PrintersFolder`, `shell:ControlPanelFolder`, `shell:NetworkPlacesFolder` and the
    folders' `::{CLSID}` open the folders in the panel too, also with `cd`. The command line of a
    shell folder runs programs in the home folder.
  - The items cannot be copied, renamed or deleted (a message says so); the commands of the
    context menu work on them.
- The trash and the network no longer show up as open FTP connections in the drive list.

## 0.61.0 (2026-12-06): Lister plugins complete
- **Lister plugins (WLX) support all of Total Commander's plugin functions** (Windows):
  - **Next file in the same window**: N / P in the Lister and moving the cursor under the quick
    view let a plugin that supports it (ListLoadNext) show the next file in its open window,
    without closing and reloading it (no flicker).
  - **Printing** (Ctrl+P) goes to the plugin that shows the file; it opens its own print dialog
    and gets the margins of Print Options. Plugins that cannot print say so.
  - **Options and position**: ANSI / ASCII (A, S), the variable width font (V), wrap (W) and
    fit to window (F) are passed to the plugin instead of switching to the built-in view; the
    "xxx%" item shows the position the plugin reports and jumps to a position in the plugin.
  - **Changes made in the plugin** (its own wrap, fit or font style, its position, "next file",
    e.g. Space at the end of a picture) show in the Lister's menu and status.
  - **Find**: plugins with a search dialog of their own (ListSearchDialog) use it for F7 and F3.
  - Plugins with owner-drawn or notifying controls get those notifications
    (ListNotificationReceived).
- **Plugins menu in the Lister**, as in Total Commander: "Internal (no plugins)" shows the file
  with the built-in viewer; below it are the plugins whose detect string accepts the file, then all
  others. A plugin chosen there shows the file even when its detect string does not accept it;
  nothing changes if it cannot show the file. The status bar names the plugin that shows the file.
- **Thumbnails from Lister plugins**: in the Thumbnails view, files without a built-in preview
  get the preview picture of a Lister plugin that makes them (ListGetPreviewBitmap), as in Total
  Commander.
- "Lister, File under Cursor" / "Lister, Marked Files" (`cm_ListInternalOnly`,
  `cm_ListInternalMulti`) and the "Quick View (Internal)" commands now really skip the plugins.
- Closing a Lister window no longer touches the half-closed window (it could crash when the
  window was closed while showing a file in hex mode).

## 0.60.1 (2026-12-06): tab padlock color, parallel directory sizes
- **The padlock of a locked folder tab has the color of the tab's text**: in dark mode the
  current tab is light with dark text, and its padlock was white, almost invisible. A text color
  of a view mode colors the padlock too.
- **Calculate Size of All Directories** (Alt+Shift+Enter, `cm_CountDirContent`; Command+Shift+Enter
  on the Mac) measures several directories at the same time (up to 8 threads), so the sizes
  appear much sooner on SSDs and network drives. The measurement has threads of its own:
  reading other directories meanwhile is not slowed down by it.

## 0.60.0 (2026-12-06): overlay icons and cloud status
- **Overlay icons of Explorer extensions (Windows)**: with overlays on (Options > Icons,
  `cm_SwitchOverlayIcons`), file icons show the overlays of the shell's icon overlay handlers, as
  in Total Commander and Explorer: version control (TortoiseGit, TortoiseSVN), backup and sync
  tools. Asking the handlers costs 10-40 ms per file, so the panels never wait for it: the
  overlays are looked up on a worker thread, the files on screen first, and drawn when known.
  After a directory is read again its overlays are asked again; the known ones stay meanwhile.
  "Reload file icons" (`cm_ReloadFileIcons`) asks for all of them again.
- **Cloud status (Windows)**: files of cloud storage folders (OneDrive, Dropbox, Google Drive
  and other clients of the Windows cloud files API) get a cloud when their data is in the cloud
  only, and a green check when they are always kept on this device. These clients no longer use
  overlay handlers for this; the state comes from the file attributes of the listing, at no cost.
- Links and shortcuts keep their link arrow without other overlays.

## 0.59.0 (2026-12-05): F7 name templates
- **The New Folder dialog (F7, Shift+F7) works like Total Commander's**:
  - **Several folders at once**: `a|b|c` creates three folders (a name in quotes may contain `|`).
  - **Name templates**: a name that starts with `<` may use the placeholders of the Multi-Rename
    Tool. `<[Y]-[M]-[D] downloads` gives "2026-12-05 downloads", `<Copy of [N]` uses the name of
    the file under the cursor. Dates and times are those of the moment the dialog opened;
    `[T1]` switches to the time of the file under the cursor, `[T4]` to the date a photo was taken.
  - **Ranges**: `<1-10>[C]` creates the folders 1 to 10, `<1-250>Project No [C:3]` "Project No
    001" to "Project No 250", `<a-e>[C]` a to e. `["prefix"C"suffix"]` adds text around the number
    and leaves the first folder without it: `<1-3>test[" ("C")"]` gives "test", "test (2)",
    "test (3)".
  - **Unique names**: `[C]` without a range adds a number only when needed: `<test[C]` creates
    "test", or "test2" if "test" exists, and so on.
  - The **"±" button** next to the name inserts the placeholders (with a `<` at the start when
    the name has none); a line below the name shows the folders a template creates, or why it
    cannot be used.
  - The name box keeps a **history** of the last 20 entries. Import from Total Commander brings
    its F7 history ([MkDirHistory]) along.
- `cm_MkDir /N="..."` (buttons, user commands) takes name templates too, e.g.
  `cm_MkDir /N="<[Y]-[M]-[D]" G`.

## 0.58.6 (2026-12-05): label fixes
- Options > Icons: the label "Icon size (pixels)" showed a stray "&"; Alt+Z now moves to the size
  box. The same fix for the labels Command, Start path and Icon file of the button and user command
  dialogs (Alt+M, Alt+S, Alt+I).

## 0.58.5 (2026-12-05): faster file icons on Windows
- **Folders with many file types and programs show their icons about three times sooner on
  Windows** (here: a folder with 30 file types, 5 programs and a shortcut is painted 307 instead
  of 949 ms after the start). File icons come from the system's icon lists without overlays.
  Before, each new file type and each program needed shell requests with overlays, 10-40 ms
  each, and program icons were requested again when painted.
- Shortcuts show Orthrus-FM's link arrow (option "Show link arrows on the icons of links and
  shortcuts") instead of the shell's; with the option off they have no arrow.

## 0.58.4 (2026-12-05): faster start on Windows
- **The window appears and the file lists are filled about 2.5 times sooner on Windows** (here:
  window shown after 159 instead of 389 ms, lists filled after 212 instead of 543 ms with saved
  settings; 225 instead of 645 ms on a first start):
  - Drive icons (drive buttons, drive list, panel header) come from the system's icon lists.
    Before, each drive needed five shell requests with overlays, about 10 ms each. Drive icons no
    longer show overlay badges such as the sharing badge of a shared drive.
  - The graphics driver, which Qt loads before it creates the first window, is now loaded in the
    background while the program starts.

## 0.58.3 (2026-12-05): smaller, blue switches
- **Switches are 2 pixels lower and blue when on** (the macOS accent color) instead of green.

## 0.58.2 (2026-12-05): pill-shaped switch knob
- **Switches look like macOS ones**: the knob of the toggle switches is a pill (a rectangle
  with half circles at both ends) instead of a circle, and the track is a little wider.

## 0.58.1 (2026-12-05): faster tab switching and painting
- **Closing a locked tab asks first**: "Tab is locked. Close anyway?" (Ctrl+W, the middle
  button, double click and the tab menu; Close All Tabs keeps locked tabs as before).
- **Tabs show their directory at once**: a tab that is left keeps its listing, and coming
  back shows it immediately while the directory is listed again in the background; the view
  changes only if the directory did. Inactive tabs are not watched for changes: Windows would
  then refuse to rename their parent directories. The kept listing keeps its sorted order too,
  so returning to a tab sorts nothing (filters such as the quick filter no longer re-sort either).
- **File lists paint about twice as fast** under the Orthrus theme: single-line cells are drawn
  without Qt's repeated text layout and keep their laid-out text for the next paint, and the
  color of the color rules is computed once per entry instead of once per column.
- **Brief view lays out large directories about 3.5 times faster**: a column is as wide as its
  widest name, so names are first estimated from their glyph widths and only the possible widest
  name of each column is measured exactly (Qt measured every name with a full text layout, 40 us
  each, twice per layout). Column widths stay exactly the same. Switching a 4,447-file directory
  to Brief went from about 470 ms to about 130 ms, mostly the one-time loading of an emoji font
  for one name; a new tab of it in Brief from about 100 ms to about 27 ms.
- **Color rules are evaluated several times faster**: simple wildcards (`*.zip`, `name*`, `name`,
  `*`) are compared as text instead of through a regular expression (10 us per entry with three
  rules before).
- Fixed: since the cached cell texts, names that start with right-to-left letters (Hebrew,
  Arabic) were drawn in right-to-left order ("txt.שלום" instead of "שלום.txt").
- A directory that brings up the scroll bar is **painted once**, not twice.
- The **drive button** of the panel header no longer asks the system for the drive icon on
  every repaint (about 10 ms per directory change).
- Clicking a tab with 4,447 files (switching on the mouse press, as TC does) went from about 61 ms
  to about 20 ms until the window is idle (Release build, Windows).

## 0.58.0 (2026-12-05): Change Attributes complete
- **Saved plugin settings** in Change Attributes (TC F2 or the "Settings (F2)" button): the
  fields of "Change plugin attributes" with their values are saved under a name, loaded again
  from the menu and deleted there.
- **OPENATTRIBUTES** applies its options (TC): `+a`/`-a`, `+r`/`-r`, `+h`/`-h`, `+s`/`-s`,
  `+f`/`-f` (subfolders), `+c` (current date and time), `+dDate`, `+tTime`, `+L` / `+L2` (load from
  the file under the cursor in this or the other panel) and the name of saved plugin settings at
  the end; `=` at the start changes the files without showing the dialog, e.g.
  `OPENATTRIBUTES =+c +t` sets today's date and keeps the times.
- **Owner and group** on macOS and Linux: Change Attributes sets a new owner and group (names or
  numbers, also recursively); "Load from file under cursor" fills them in.

## 0.57.0 (2026-12-04): printing complete
- **Print dialog** for file lists (Files > Print > File List / With Subdirectories, TC): the
  preview with the **font**, the page and zoom shown, the **printer** and its **setup**,
  **margins** (0 = the printer's smallest) and the **header** line (%p %t %d %D %T, empty = no
  header), Print with a page range or the current page, and **duplex**: the odd pages first, then,
  after the printed pages are put back, the even pages on their backs. The dialog keeps its
  settings, as TC does.
- The file list prints only the **marked entries** (all of them when none is marked); the Brief
  and Thumbnails views print the names only. **With subdirectories** asks for the number of
  levels (-1 = all) and the files to print (`*.doc *.txt`, `*.* | *.bak`).
- **Lister: Print Options** (File menu): fixed and variable width printer fonts and margins;
  printing uses them, prints the selected text when Selection is chosen, and prints pictures
  in their own size, shrunk to the page only when larger.
- **Print file** (Ctrl+F9) prints every marked file.
- The TC import takes Lister's printer fonts and margins (`[Lister]` Font4, Font5,
  LeftMargin, ...).
- Fixed: printing a file list with subdirectories always stopped after reading the folders, as
  if it had been cancelled.

## 0.56.0 (2026-12-04): copy options, parameters of cm_Copy, cm_Edit, cm_MkDir, cm_CreateShortcut
- **Copy dialog options** (F5/F6, TC): the Options button shows what happens with existing
  files (ask, overwrite all, skip all, overwrite older, auto-rename copied or target files,
  larger/smaller, ...) and whether read-only, hidden and system files are overwritten and files
  that cannot be read are skipped without asking; Save makes them the dialog's defaults.
  **Verify** reads every copy again and compares its BLAKE3 hash with the original's (a
  difference is an error with Retry; a move deletes its source only after a good copy).
  **Keep relative paths** appears for search results and the branch view: the files keep their
  subdirectories in the target. When folders (or files, e.g. search results) are selected in the
  target panel, F5 can **copy to all of them** at once.
- **F2 Queue** in the copy dialog now also queues local copies in the background transfer
  manager (it started them at once).
- **cm_Copy / cm_RenMov parameters** (buttons, user commands, the command line): T="target",
  W="filter", O0..8 (overwrite mode), V, H, S, R, A, B2 (queue) and G (start at once, without
  the dialog), e.g. `cm_Copy /V0H1T="c:\test\"W="*.txt"G`.
- **cm_Edit parameters**: C (create missing files), T (a copy of the first file with the same
  extension in the Templates folder, or T="folder"), N="name|name" (or quoted names), G
  (without asking), L0..L3 (only create, editor, associated program with the internal
  associations first, the system's program) and V="verb" (Windows shell verbs such as print).
- **cm_MkDir parameters**: several names, L0..L2 (only create, cursor on the folder, open it),
  S="base" (created when missing) and s="base" (must exist), W (no warnings).
- **cm_CreateShortcut parameters**: T="folder", W="mask", O1/O2/O4 (replace, skip or auto-rename
  existing links) and G.

## 0.55.0 (2026-12-04): Multi-Rename Tool: dates of photos and videos ([T4])
- **[T4]** in the Multi-Rename Tool switches the date and time placeholders after it to the
  time a photo was taken or a video recorded (TC): the EXIF date of JPEG, TIFF and TIFF-based
  raw files (DNG, CR2, NEF, ARW, ...), PNG, WebP and HEIF/HEIC/AVIF images (DateTimeOriginal,
  else DateTimeDigitized, else DateTime), and the creation time of MP4, MOV and 3GP movies.
  Files without such a time keep their name (the preview says why in the tool tip). [T4] and
  [T1] are in the "+" menu. Times are read once per file and remembered while the file does not
  change.

## 0.54.0 (2026-12-04): colors by saved searches, "older than" in Find Files
- **Colors by file type by saved search** (TC color filters by search filter): a rule's file
  types can be `>Name`, a saved search of Find Files, picked from the list that Add and Edit
  now offer. Such a rule colors by everything a listing knows: name mask, date range, "not
  older than", "older than", size and attributes (a search with only a name mask colors like
  the mask). Text, plugin and duplicate conditions are left out. Ages are measured when the
  folder is listed; saving or deleting a search updates the colors at once.
- **Find Files: "Older than"** on the Advanced page, alone or together with "Not older than"
  for files between two ages (TC).
- **Import from Total Commander**: color filters that name a saved search (`>Name`) keep it
  and bring the search along, and saved searches get their options from TC's `SearchFlags`:
  date range, "not older than", size, attributes, duplicates, regular expressions, case and
  whole words, archives (the fields were checked against TC 11's own color filters).

## 0.53.4 (2026-12-04): rounded splitter grip
- **The separator between the panels** (and every other splitter) shows a short rounded bar
  in the Orthrus look instead of three dots; it gets darker while the mouse is over it and
  while it is dragged.

## 0.53.3 (2026-12-04): check marks in menus
- **Menu items that can be checked** show a plain check mark when they are on and nothing
  when they are off, instead of a square box with or without a check mark (Orthrus look;
  items in a group of choices keep their dot).

## 0.53.2 (2026-12-04): color dialog starts with the default color, colors by file type
- **Orthrus look by default** on every platform (it was the default on Linux only); the
  native look stays one choice away in Options > Colors. Existing installations switch to the
  Orthrus look once (the native look may go away in a later version).
- **Color buttons** (Options > Colors) set to "Default" open the color dialog with the
  default color their swatch shows (e.g. the blue-gray cursor), not with the text color.
- **Colors by file type** follow the other colors in dark mode: the table has one color
  column (the "Dark mode color" column and button are gone) that shows each rule's color as
  the current mode draws it, inverted in brightness when that option is on, and a color chosen
  in dark mode is what dark mode shows. A rule's own dark mode color belongs to the separate
  dark mode set ("Edit: Colors of dark mode"); importing TC settings whose color filters have
  dark colors turns that set on.

## 0.53.1 (2026-12-04): owner's issues: color buttons, current tab in dark mode
- **Color buttons** (Options > Colors) are one rounded button again in the Orthrus look: the
  arrow that opens the "Default" menu sits behind a divider instead of in a second button. The
  same goes for every button with a menu part.
- **The current folder tab stands out in dark mode**: it is light gray (75% white) with dark
  text, in the native and in the Orthrus look, on every platform (on macOS it was black).

## 0.53.0 (2026-12-04): rounded controls in the Orthrus look
- **Rounded controls**: the Orthrus look (Options > Colors > Theme) draws buttons, tool
  buttons, combo boxes, text fields, spin boxes, progress bars, sliders, check boxes and radio
  buttons flat, with rounded corners. Scroll bars show a thin rounded handle that grows while
  the mouse is over the bar; their arrow buttons stay, drawn as plain arrows. Check boxes and
  radio buttons are filled with the highlight color when they are on. Everything takes its
  colors from the light or dark palette and the custom colors, as before.
- **"Rounded corners"** next to the theme sets the radius (default 5 pixels, up to 12); 0 gives
  Qt's Fusion style as it was. The native look is unchanged.

## 0.52.1 (2026-12-04): owner's issues: dark mode colors, Ext column
- **Colors in dark mode** (Options > Colors, without "Separate colors for dark mode"): the page
  showed the custom colors as "Default" when it was opened in dark mode, and a color chosen in
  dark mode did not change light mode. Now one set of colors serves both modes and the buttons
  show each color as the current mode draws it, with its value: with "Invert the brightness"
  (the default) a color chosen in dark mode is shown exactly as chosen there and inverted in
  light mode, and the other way round. The open page follows the system when it switches
  between light and dark. Colors that 0.51.4 kept for dark mode only are taken over.
- **The Ext column is back** when the extension follows the name (Options > Display): it stays
  empty, but a click on its header sorts by extension.

## 0.52.0 (2026-12-04): Lister for files of any size
- **Text of any size in the Lister** (F3, quick view): the text modes (ANSI, ASCII, UTF-8,
  UTF-16, code pages) showed only the first 16 MB of a file. Larger files are now shown whole:
  the Lister opens them at once and finds their lines in the background (the scroll bar grows
  while it counts), and only the lines on the screen are decoded. Wrapping, the fonts and zoom,
  selecting with the mouse (double click: a word), Ctrl+A, Ctrl+C, going to a position in
  percent and printing (the first 4 MB) work as for smaller files.
- **Search in large files**: plain text is searched in the file's bytes (fast; case-insensitive
  for ASCII letters), regular expressions, whole words and case-insensitive non-ASCII text line
  by line; both directions, wrapping around at the end.
- Lines longer than 8192 bytes are broken there in large files (a file without line breaks
  stays readable).
- Hex and binary searches without "Case" are much faster in large files.

## 0.51.4 (2026-12-04): owner's issues: Windows 10 dark mode, dark colors, columns, switches
- **Dark mode with the native look on Windows 10**: the Windows 10 style has no dark look, so
  the window stayed light. In dark mode the native look now uses Qt's Fusion style with dark
  colors there, and follows the system when it switches between light and dark.
- **Choosing colors in dark mode**: without "Separate colors for dark mode", Options > Colors now
  shows the colors of the current mode. A color chosen in dark mode is shown exactly as chosen
  (it was inverted in brightness) and only in dark mode, so the light colors stay as they were.
  Colors without a choice of their own are shown as dark mode shows them (inverted light
  colors, when that option is on).
- **No Ext column when the extension follows the name** (Options > Display): the column only
  stayed empty. Ctrl+F4 still sorts by extension.
- **Resizing columns**: with "Adjust the columns to the width" (the default) only the Name
  column's divider followed the mouse; dragging another divider made the Name column shrink
  instead, so that column kept growing while the divider stayed. Now every divider follows the
  mouse and the column right of it gives or takes the room (as in Total Commander); a neighbor
  at its smallest width stops the divider, and the last column keeps reaching the right edge.
- **Switches** (in dialogs) show their new state right after a click or Space; they only showed
  it when a dialog opened again.

## 0.51.3 (2026-12-04): release notes of every version, public changelog
- **Release notes**: not every version is released on its own (0.51.1 is part of 0.51.2, 0.49.0
  and 0.50.0 of 0.51.0). A release's notes now hold the changes of every version since the
  previous release, each under its own heading; the notes of the releases since 0.47.0 were
  completed the same way.
- **Changelog**: the complete changelog (CHANGELOG.md) is published next to the user guide on the
  releases site, and every release links to it.
- No change to the program itself.

## 0.51.2 (2026-12-03): no Restart as Root on macOS
- **Restart as Root is no longer offered on macOS**: the root instance came up, but its menu bar
  did not respond. macOS does not support programs with windows running as root (the system does
  not treat such a process as an application of the logged-in user). Windows and Linux keep the
  command. The roadmap describes the planned replacement: a root helper without a window that
  does the file operations which need rights, as Apple recommends and as Total Commander does
  with its "As Administrator" button.

## 0.51.1 (2026-12-03): owner's issues: root mode, archive drag, switches, faster tabs
- **Restart as root / administrator** (Commands menu, `om_RestartAsRoot`): saves the state and
  starts Orthrus-FM again with root rights after the system's password prompt (macOS
  administrator prompt, Linux pkexec, Windows UAC), with the same settings file and directories;
  the old window closes once the new one runs. A process with root / administrator rights (also
  one started with sudo, or an elevated Windows process) shows a red strip with "root" /
  "Administrator" below the button bar and says so in the window title. As root the drive menu
  and the drive buttons also offer root's home (`~root`) and the home of the user who started it;
  the settings files written as root are given back to that user at the end.
- **Drag from archives**: files and folders inside an archive can be dragged like any others:
  onto a panel or folder tab they are unpacked as with F5 (Shift moves them out of the archive),
  onto an archive in the other panel they are packed into it, and other programs get them
  unpacked to a temporary folder when they are dropped there.
- **Switches instead of check boxes** in the dialogs and option pages (text left, the switch at
  the right edge); check boxes with a third "don't care" state stay check boxes. The quick search
  Filter button is a "Filter" switch.
- **Folder tabs** switch about 40% faster between big directories: the list is sorted once
  instead of once per restored setting, and names are compared through collation keys.
- **Panel separator menu**: a right click on the separator between the panels offers the splits
  20/80 to 80/20 and "Show vertical button bar" (TC).
- **Colors**: "Invert the brightness of custom colors in dark mode" (Options > Colors, on by
  default): colors without a dark mode color of their own keep their hue, but light ones become
  dark and dark ones light. The active panel's header is grey in dark mode and light yellow in
  light mode by default; menu separators are lighter in dark mode; the color buttons show the
  real default color after "Default" (it was almost invisible in dark mode). With an inverted
  cursor the inactive panel shows the cursor as a frame.
- **Status line sizes** default to the new style "Automatic": each size with its own unit
  (`10 B / 10.1 TB`); Options > Data Formats offers it for the headers and footers.
- The **Name column** can be resized with the mouse also when the extension follows the name; with
  "Adjust the Name column to the window width" a dragged Name column takes the space from the
  next column.
- The **Directory Hotlist** checks the entry of the current directory.
- **Packing** runs on threads of lower priority (Windows below normal, macOS utility QoS, Linux
  nice 10), also the compression threads of the 7z writer.
- An inaccessible directory (e.g. on a network drive that is not mapped) is no longer reported
  as an archive: only existing files are treated as archives.
- The history menu no longer overlaps its button by a pixel or two when long paths are shortened
  to fit left of it.

## 0.51.0 (2026-12-03): display complete: icons, data formats, dark mode colors
- **Options > Icons** (TC's Icons page, cm_IconConfig): all icons with the own icons of programs,
  links and icon files, one icon per file type, only the standard folder and file icons, or none;
  own icons also on network drives (off avoids slow networks), link arrows, a red "!" on the icons
  of hidden and system files and pale icons of hidden files; the icon size of the file lists (8
  to 64 pixels) and extra space around the icons; the system's drive icons or simple ones; icons
  of the commands in the main menu.
- **Options > Data Formats** (TC's Tabstops/Data formats, cm_ConfTabChange): the size style of the
  file lists and, separately, of the headers and the status line (bytes, kilobytes, or dynamic
  units with 0, 1 or 2 decimals up to MB, GB or TB, as in Total Commander); the date order (as in
  the system, month, day or year first), the century, a 12 hour clock, seconds, and own
  separators for dates, times, thousands and decimals, with an example line; whether the status
  line counts directories; the widths of the Full view's columns. Dragging a column divider keeps
  the new widths (for both panels and the next start); "Adjust the Name column to the window
  width" can be turned off for a fixed Name column.
- **Dark mode colors**: Options > Colors has "Separate colors for dark mode" with a second set of
  all colors, edited with the "Edit: Colors of light/dark mode" switch; colors by file type have a
  dark mode color of their own ("Dark Mode Color" button, or double-click the column). Orthrus-FM
  switches the colors when the system switches between light and dark mode.
- **View modes**: a dark mode background, background 2 and tab color; a **tab icon** (an icon,
  image or program file, `file,index` for one of several icons); **auto-run commands** as in Total
  Commander: internal or user commands separated by commas when the mode starts, after `|` those
  when it ends, `*` in front also after each directory change within the mode, `-` in front not
  when switching folder tabs (e.g. `cm_SrcThumbs|cm_SrcFull`).
- **Import from Total Commander** also takes the icon settings (Showicons, ShowEXEandLNKicons,
  IconsOnNet, ShowHiddenSystemOverlay, Iconsize32, OldDriveIcons, IconsInMenus), the size styles,
  century, seconds and DirsInFooter, the [ColorsDark] set (as separate dark mode colors) and the
  dark colors of color filters. TC's view modes are still not imported.
- Fixed: changing options did not apply the new colors of the view mode in effect; the view mode
  editor showed "&" in some labels.

## 0.50.0 (2026-12-02): FTP complete: folders, master password, firewalls, server types
- **Folders of saved connections** in the connect dialog (Ctrl+F): "New Folder...", drag
  connections onto a folder, or type `Folder|Name` as the session name. Folders are renamed with
  "Edit..." and deleted (with their connections) with "Delete".
- **Master password** ("Encrypt..." in the connect dialog, as in Total Commander): saved passwords
  are encrypted with a key derived from the master password (PBKDF2-SHA256 with 100,000 rounds;
  every password is encrypted and authenticated with HMAC-SHA256), so the settings file holds no
  usable password. The master password is asked once when a protected connection opens, and again
  after the window was minimized. Set, change or remove it; "Encrypt All Saved Passwords" protects
  the passwords saved before; the connection details have "Protect the saved password with the
  master password".
- **Firewall (proxy server)** in Options > FTP: HTTP proxy with CONNECT, SOCKS4, SOCKS4A, SOCKS5
  (also with host names resolved by the proxy), and the FTP firewalls `USER user@hostname` and
  `USER user@firewalluser@hostname` with `PASS pass@firewallpass`. Saved connections use it with
  "Use firewall"; typed URLs use it whenever one is set.
- **Connection details**: "Send commands" after connecting (separated by `;`, `;;` for a
  semicolon; commands the server refuses are skipped), a keep-alive command (NOOP by default) sent
  every N seconds while the connection is idle (up to an hour after its last use), and a server
  type.
- **Custom server types** ("Define..." next to the server type) with Total Commander's definition
  strings, e.g. `pppppppppp !S* TTT DD UUUUU n*`: several definitions per type (the one with the
  fewest errors reads the line; lines with more than 2 errors are skipped), entries on two lines
  (`\`), month names of other languages (`TTT=...`) and sizes in blocks (`S=1024`). The
  dialog reads a listing from the server (or takes a pasted one), shows how the line under the
  cursor is read and loads definitions from a Total Commander definition file.
- **Options > FTP**: retries when the server is busy ("421 Too many users", "530 ... maximum
  number ..."; 10 retries 5 seconds apart by default), auto-resume of transfers that receive no
  data for 30 seconds or break off (downloads continue at the received size, uploads at the size
  of the file on the server), active (PORT) mode on a range of ports, and a log file of the
  dialog with the servers (`ftp.log` next to the settings by default; passwords are masked).
- Not available: compression during transfers (MODE Z) and direct server-to-server copies (FXP),
  which libcurl does not support; copies between servers still go through a temporary file.

## 0.49.0 (2026-12-02): archives complete: volumes, packer options, parameters
- **Multi-volume archives**: the Pack dialog's "Split into volumes of" writes any archive type as
  volumes `name.zip.001`, `name.zip.002`, ... (as 7-Zip does; 7-Zip and other programs open them).
  Type a size (`700 MB`, `4.7 GB`, `100 MiB`, `650m`) or pick CD, DVD, Blu-ray or the largest
  FAT32 file. Volume sets open, unpack and test from their first file: `.001` sets and RAR sets
  (`name.part1.rar`, or `name.rar` with `name.r00`, ...). They cannot be changed; when volumes of
  the name exist you are asked whether to overwrite, skip or rename.
- **Options > Packer** (also cm_PackerConfig, cm_ZipPackerConfig, cm_7ZipPackerConfig and the Pack
  dialog's "Configure..." button), with Total Commander's Packer, ZIP and 7-Zip settings:
  - open archives like directories with Enter (turned off, Enter opens them with their program;
    Ctrl+PgDn still enters them),
  - test archives after packing (on by default): "Move to archive" deletes the files only after
    the new archive passed its test,
  - give packed archives the date of their newest file,
  - keep unpacked files whose check fails (bad CRC); by default they are deleted,
  - default compression of ZIP (also tar.gz, tar.bz2, tar.xz, tar.zst) and of 7z, the ZIP method
    (Deflate, BZip2, LZMA, XZ, Zstandard), the ZIP encryption (AES-256, AES-128, ZIP 2.0), the 7z
    method (LZMA2, LZMA, PPMd, BZip2, Deflate) and the number of threads.
  The Pack dialog starts with the packer's default level and chooses the encryption method next to
  "Encrypt".
- **Command parameters** as in TC: cm_PackFiles, cm_CopyToArchive and cm_MoveToArchive take
  `/T="archive"` (`/T=""` = the source folder), `/D /R /S /M /A /B` (the dialog's check boxes,
  each with an optional 0 or 1), `/O1..8` (overwrite all, skip all, overwrite older, ...),
  `/C0..3` and `/P="password"` (encryption), `/E="7z"` (packer), `/Z0..10` (ZIP level, 10 = LZMA),
  `/F="-mx=9 -m0=PPMd -mmt4 -v700m"` (7-Zip switches) and `/G` (pack at once, without the dialog).
  cm_UnpackFiles takes `/T="folder"` (`/T="."` = the archive's folder), `/D`, `/O`, `/S`,
  `/P="password"`, `/W="*.txt"` (`/W=""` unpacks the selection of an open archive) and `/G`.
- **ZIPFROMLIST** knows `-o`, `-os`, `-on` (overwrite all, skip all, overwrite older) and
  `-c0`..`-c3` with an optional password (`-c3secret`: AES-256).
- **Log file**: packing, archive tests, changes inside archives (delete, rename, new folder) and
  operations on file system plugins are logged too.
- **Import from Total Commander** takes the packer settings (`[Packer]`) along with the options.

## 0.48.1 (2026-12-02): update test release
- No changes from 0.48.0 other than the version number. This release lets an installed 0.48.0
  update itself (Windows installer and zip, macOS package, Linux portable installation), to test
  the update path.

## 0.48.0 (2026-12-02): locked tabs like TC, hotlist on the path, font sizes, Defender, LF settings
- **Locked tabs** ("Locked, but directory changes allowed"): a tab now returns to its locked
  directory as soon as you switch to another tab, as in Total Commander, instead of when you come
  back; the cursor stands on the subdirectory you were in. Options > Folder tabs > "Return to the
  locked directory when switching to another tab" turns it off.
- **Hotlist**: a double click on the path above a panel (beside the path parts, or on the free
  space) opens the directory hotlist, as in TC. A single click there still edits the path, once
  the double-click time has passed.
- **Font sizes 13 and 15** in the font dialog. Windows and Linux now use the same font dialog as
  macOS (Qt's own dialog lists only its standard sizes).
- **Right mouse button**: holding it opens the context menu after 0.7 seconds by default (was 1
  second); a saved value stays (Options > Operation).
- **Microsoft Defender** (Windows installer): an installation for all users can exclude the
  program folder from Defender's scans ("Exclude the program folder from Microsoft Defender
  scans", checked by default; also applied by updates). Only Orthrus-FM's own files are
  excluded, not the files it works with; uninstalling removes the exclusion.
- **Settings files with LF line ends**: the settings file (when the program ends), exported
  settings and saved folder tabs are written with Unix line ends on Windows too, so they are the
  same on every platform. They were UTF-8 already.

## 0.47.2 (2026-12-01): history menu exactly at the button
- **History button**: the menu is placed when it appears, with its final width: with shortened
  paths it could end up to 2 pixels right of where it belongs (seen on the Mac), i.e. over the
  button's edge. Its tests also wait until the test window has settled.

## 0.47.1 (2026-12-01): Windows updates through the installer, version resource, history menu
- **Updating an installed copy on Windows**: a copy installed with the installer is now updated by
  the release's installer instead of the portable zip. "Update Now" downloads it, closes the
  program, runs it without its pages (only the progress shows; for an installation for all users
  in Program Files Windows asks for permission) and starts the new version. Until now the zip's
  files were copied over the installation, which fails in Program Files (only administrators may
  write there): the program closed and the old version came back without a word. A portable copy
  in a folder without write access is no longer offered "Update Now" (Windows reported such
  folders as writable).
- **After an update** the program says whether it was installed ("Orthrus-FM has been updated to
  version ...") or not, with the exit code of the installation and its log.
- **Version in the file properties**: OrthrusFM.exe showed an old version in Explorer's file
  properties (0.45.0 said 0.42.0, 0.47.0 too): the build did not compile the version resource
  again when only the version changed. The release script now checks it.
- **History button**: its menu ends just left of the button also with long paths, which are
  shortened in the middle (the full path is the item's tool tip); the menu is measured with the
  font it is shown with. (The 0.47.0 change was not visible on Windows because the update to 0.47.0
  had not been installed.)

## 0.47.0 (2026-12-01): import from Total Commander, links, icons, drives
- **Import from Total Commander** (Configuration > Import from Total Commander): reads TC's
  wincmd.ini (the one TC uses is preselected on Windows) and lets you choose what to take over:
  options (layout, display, operation, quick search, folder tabs, confirmations, editor, log file,
  ignore list, both button bars), colors and fonts (TC's dark mode colors when it uses them; colors
  by file type, also those of saved searches), custom columns and fields by file type, redefined
  hotkeys, saved searches, the directory hotlist, the Start menu and the user commands
  (usercmd.ini), internal associations, plugins (the 64-bit files on Windows), the folder tabs with
  the panels' directories, views and sort orders, and the histories (directories, command line,
  masks, Find Files). Only what the file has is changed; paths of Windows are left out on macOS and
  Linux. Values that TC writes as UTF-8 in its 8-bit file (e.g. Hebrew folder names) are read
  correctly, here and in .bar and .mnu files. For scripts: `OrthrusFM --import-tc-settings
  wincmd.ini` (with `--settings-categories`).
- **Icons** can be turned off (Options > Display > "Show icons next to the file names").
- **Links**: symbolic links and Windows shortcuts (.lnk) show `<LNK>` in the Size column, and their
  tip names the target ("Link to: ..."). Enter or a double click on a shortcut to a folder opens
  the folder instead of Explorer.
- **History button**: its menu opens next to the button (ending just left of it) instead of at
  the left side of the panel; Alt+Down still opens it below the path.
- **Hotlist of a new installation**: the home folder, Documents, Downloads, Desktop, Pictures and
  (Windows) Videos; Documents, Downloads and Pictures on Windows and macOS.
- **Drives on macOS and Linux**: network shares and removable media (USB sticks, external disks,
  disk images, phones) get their own icons in the drive menu and bar; on Linux the network places
  and phones that the desktop mounts (GVFS) are listed too, with names such as "media" for
  smb://nas/media. Volume names keep their case on the drive buttons; system mounts below /usr are
  hidden.

## 0.46.0 (2026-12-01): content plugin fields everywhere
Fields of content plugins (TC's WDX plugins) and the built-in `[=tc....]` fields of the custom
columns now work everywhere Total Commander uses them. Each place has a list of file types (masks)
with the fields to use; the first matching type counts.
- **Change Attributes**: a new section "Change plugin attributes" sets fields that plugins can
  change (e.g. comments or tags), on all selected files and with "Recurse subdirectories" also
  below. A value can be made of the file's own fields ("+": e.g. `[=tc.name]` as the comment), a
  plugin's own edit dialog opens with "Plugin Dialog...", and "Load from file under cursor" loads
  the plugin values when plugin fields are chosen. Columns show the new values right away.
- **File tips**: Options > Display > "User-Defined Tips..." shows other fields by file type below
  the name, e.g. picture dimensions from an EXIF plugin. Values that a plugin is still reading
  appear in the open tip when they arrive.
- **Thumbnails**: a new Options page "Thumbnails" sets the thumbnail size and the custom fields
  below the names (for all files, or by file type); the cells grow by as many lines as needed
  (cm_ThumbnailsConfig).
- **Overwrite dialog**: "Custom fields" shows fields of both files below their size and date; "+"
  defines them.
- **Synchronize Directories**: the button behind "By content" (">>", "++" when on) compares files
  of chosen types by plugin fields instead of their bytes, e.g. MP3 tags, or as text with
  `[=tc.compare as text]`, which ignores whether lines end with CR LF, LF or CR. All fields must be
  equal, or at least one when the list starts with `|`.
- **Find Files**: "Plugins:" also searches the text that plugins return, e.g. the text of PDF or
  Word files through a plugin; full text fields are read piece by piece and found across the
  pieces. "Find duplicate files" has "same plugin fields" (e.g. `[=tc.name:1-3]` or a plugin
  field), alone or with the other criteria.
- **Reread** (Ctrl+R) asks content plugins for their values again; plugin menus leave out full text
  fields, which only searches can use.

## 0.45.0 (2026-11-30): 7z packing on several threads
- **7z archives are compressed on several threads** (up to 8 threads, 4 at levels 4-6, 2 at
  levels 7-9 for the memory of the large dictionaries, as for xz): the data is cut into blocks of
  three dictionary sizes, which liblzma's LZMA2 encoder compresses in parallel, and the blocks are
  joined into one solid LZMA2 stream, as 7-Zip itself does with several threads. 176 MB took 6.9 s
  instead of 38 s on 8 threads; the archives open in 7-Zip (tested: "Everything is Ok") and in
  every libarchive reader. This applies to new 7z archives and to files added to existing ones;
  storing without compression (level 0) still uses libarchive.

## 0.44.1 (2026-11-30): fixes from the review of 0.43.1
- **Dialogs on macOS**: confirmations (delete and all other message boxes) are Qt's own dialogs
  instead of the system's alerts, which ignored the cursor keys: the cursor keys move between the
  buttons and Enter presses the chosen one, as on Windows and Linux.
- **Font dialog**: sizes go up to 48; clicking a size selects it (the list scrolled under the
  mouse, so a click could pick a neighboring size).
- **Settings file**: no Qt special values are left: empty lists (e.g. an empty command line
  history) remove their key instead of "@Invalid()", and the time of the last update check that
  an earlier version stored as "@DateTime" is rewritten as ISO text at the start.
- **Find Files**: "Go to File", a double click on a result and "Feed to Listbox" close the window,
  as in TC; reopening it (Alt+F7) shows the last search with its results, in the current
  directory; after a restart the window starts with the last search's mask, text and options.
- **Lister**: byte counts carry their unit ("1,234 B") in the status line and the directory
  summary.

## 0.44.0 (2026-11-30): size units, macOS updates through the installer package
- **Size units** (Options > Misc): sizes with a unit are shown in kB, MB, GB and TB of 1000 bytes
  (the default, as drives are labeled and macOS counts) or in KiB, MiB, GiB and TiB of 1024 bytes.
  Before, values of 1024 were labeled "TB" (a 2 TB drive showed as "1.8 TB"). This covers the free
  space in the path header and the drive menu, the totals in the status line ("kB" / "KiB" instead
  of TC's "k"), the sizes of Calculate Space, Synchronize Directories, file operation and transfer
  progress, the system information, custom columns with dynamic units, and the size units of Find
  Files. The Size column keeps exact byte counts.
- **macOS updates**: "Restart to Update" downloads the release's installer package, removes a
  quarantine flag, installs it into Applications (macOS asks for an administrator password: a
  package for Applications cannot do without), closes Orthrus-FM and starts the new version.
  Before, a copy installed from the .pkg (owned by the system) could not update itself.

## 0.43.1 (2026-11-30): fixes from macOS testing
- **Quick filter**: a character that would leave no file is not accepted, as in TC (the quick
  search without the filter already worked that way).
- **Lister**: large images fit the window again (they were fitted to the initial size of the image
  page: 1 % - 9 %); + and - zoom from the fitted scale instead of jumping to 125 % / 80 %; the
  status line shows the image's width x height.
- **Icons**: the hotlist button shows a flame instead of "*"; locked folder tabs show a padlock
  instead of "*" (Options > Folder tabs: "Show locked tabs with a lock icon"; a tab that left its
  locked folder still starts with "!").
- **Dialogs**: the cursor keys move between the buttons of message boxes and other button rows,
  and Enter presses the chosen button, on all platforms. On macOS Tab reaches buttons and check
  boxes too, as with the system's keyboard navigation switched on.
- **macOS**: a font dialog of its own lists the system font first as "System Font" (Qt's dialog
  leaves it out and silently switched to Helvetica when only the size was changed); folder tabs
  in dark mode: the current tab is black, the others dark gray, without the blue stripe; Back and
  Forward also with Command+[ / Command+] and horizontal swipes, which mouse software often sends
  for the side buttons; "Move icon to the system tray when minimized" is disabled (also on Linux
  desktops without a tray); the Full Disk Access message says that macOS lets no program ask for
  this permission, and "Open System Settings" also shows Orthrus-FM in the Finder, to drag it into
  the list.
- **Settings file**: window positions are plain numbers (x, y, width, height, maximized) instead of
  Qt's binary values, the divider between the panels is a percentage, the time of the last update
  check is an ISO date, and empty lists are empty texts instead of "@Invalid()". Values written by
  earlier versions are read once and replaced.

## 0.43.0 (2026-11-30): Compare by content complete
- **Typing in edit mode** (F6): both files can be edited directly, with a text cursor, selections
  (Shift+cursor keys, mouse, double click selects a word, triple click a line, Ctrl+A), Ctrl+Left/
  Right word moves, Backspace/Delete (with Ctrl: whole words), Enter, Ctrl+C/X/V and input methods.
  Text typed into a gap becomes a line of that side. The comparison follows each change; as in TC,
  new and changed lines get the line number 0 and stay visible with "only differences". Undo
  (Ctrl+Z, Alt+Backspace) takes back typed words at once and puts the cursor where it was.
  F2 / Shift+F2 jump to the next / previous changed characters, also in the following lines.
- **Resync comparison from here** (context menu): click a line on each side to align them by hand
  when the comparison went out of step, e.g. after paragraphs moved; several alignments can be
  combined and survive editing.
- **Layout**: "Above Each Other" shows the files one above the other for wide texts; the divider
  between the files can be dragged; "Font..." chooses the font of both files and the two-line list.
  These settings, the options below and the window position are kept.
- **Options of TC's compare tool**: "Ignore frequent lines" (blank lines and braces do not end a
  difference, on by default as in TC), "In-line sync" 0-3 (characters by position for tables,
  anywhere, at spaces, or at your own separators), and under Options: ignore line numbers at the
  line starts, end a difference only after 1, 2, 3 or 5 matching lines or compare line by line,
  backups when saving, deleting them when closing, always a byte order mark for UTF-8/16.
- **Saving**: Ctrl+S opens a save dialog that saves either file, also under another name; the old
  file is kept as name.bak (TC's default, can be turned off).
- **More**: the encodings include the code pages of the Lister; files can be dropped on the path
  fields; find (Ctrl+F) has case sensitivity and a search direction (Ctrl+F3 reverses it, Shift+F3
  searches upwards once), selects the found text in edit mode and underlines all occurrences;
  read-only mode: Space/Insert select lines, Left/Right scroll by one character, Alt+Left/Right by
  30; each side keeps its own cursor and selection; Ctrl+Tab jumps to the two-line list and back.
- **Colors**: Options > Colors has TC's colors of Compare by content (text, background, lines with
  differences, changed characters and bytes, selection, search results) and of the selected lines
  in Synchronize Directories.
- Typing in large files stays fast: changes inside lines update only their rows, and the full
  comparison follows when typing pauses (100,000 lines: 3 ms per key instead of 38).

## 0.42.0 (2026-11-29): terminal choice, Full Disk Access, threaded packing
- **Terminal**: Options > Viewer/Editor chooses the program of Commands > Open Terminal: Automatic
  (as before: Command Prompt, macOS Terminal, $TERMINAL or the first terminal found on Linux), the
  common terminals of the platform that are installed (Windows: Command Prompt, Windows
  PowerShell, PowerShell 7, Windows Terminal, Git Bash; macOS: Terminal, iTerm2, Ghostty,
  WezTerm, Alacritty, kitty, Warp; Linux: GNOME Terminal, Ptyxis, Konsole, Xfce Terminal, MATE
  Terminal, Tilix, Terminator, kitty, Alacritty, WezTerm, foot, xterm) or terminals of your own:
  a name and a command line in which `%P` stands for the folder.
- **macOS Full Disk Access**: at the start Orthrus-FM checks whether it may read all files; if not,
  it explains what macOS then blocks (Desktop, Documents, Downloads and external volumes need a
  permission each, Mail, Messages, Safari and Time Machine stay closed, folder sizes miss what
  cannot be read) and opens System Settings > Privacy and Security > Full Disk Access on request
  ("Don't Ask Again" stops the question). Configuration > Full Disk Access shows the state any
  time. The app also names itself in macOS's permission questions for Desktop, Documents,
  Downloads, removable and network volumes, and for controlling Terminal. Note: the app is signed
  ad hoc, so after an update macOS may ask for the permission again.
- **Packing with several threads**: tar.xz and .xz use up to 4 threads (2 at levels 7-9, which need
  much more memory per thread), tar.zst and .zst up to 8; with 256 MB of text, tar.xz level 6
  took 36 s instead of 120 s and tar.zst level 9 0.8 s instead of 3.8 s (16 cores). ZIP (deflate)
  and 7z (LZMA2) stay single-threaded: libarchive has no threaded mode for them.

## 0.41.1 (2026-11-29): macOS testing fixes
- **New defaults**: names sort naturally (file2 before file10), holding the right mouse button opens
  the context menu after 1 second instead of 2.5, and the file lists use 14 pt on macOS (12 pt
  elsewhere). Settings saved by an earlier version keep their values (Options > Display and
  Operation; "Reset Page" sets the new defaults).
- **macOS**: the font of the file lists, the main window and the dialogs can be changed again
  (Qt's font dialog replaces the system font panel, whose choice did not arrive); the current
  folder tab is marked with an accent stripe in light and dark mode; Pack is Control+Command+F5,
  since Command+F5 turns VoiceOver on; Check for Updates is in the application menu below About
  Orthrus-FM.
- **Options**: Configuration > Options (Settings on macOS) opens the page shown last.
- **Space on a folder** measures it with a native directory walk instead of a file information
  object per entry (about ten times faster on macOS: 139,000 files in 0.6 s instead of 6 s), and a
  spinner turns in the folder's Size column while a measurement takes longer than half a second.
- **Mouse**: the back and forward buttons walk the directory history of the panel under the mouse.
- **Search results / branch view**: F2, Ctrl+R (also the Refresh button) and Back return to the
  normal file display of the folder, as in TC.
- **Keys**: Alt+'+' and Alt+'-' of the main keyboard (Command+'+' / Command+'-' on macOS) select
  and unselect all files with the extension under the cursor, like Alt+Num+ / Alt+Num-.
- **Pack**: changing the packer always changes the extension of the archive name, also when an
  archive of the proposed name exists (before, that archive was updated in its own format); an
  archive of the new name is updated if it exists.
- Function key bar: "F7 New Folder"; About Qt is no longer in the Help menu (the command
  om_AboutQt stays).

## 0.41.0 (2026-11-29): file tools complete
- **Checksums**: BLAKE3, SHA224, SHA384, SHA3-224 and SHA3-384 join CRC32, MD5, SHA1, SHA256,
  SHA512 and the other SHA3 sizes (all of TC's methods). "Create a separate checksum file for each
  directory" writes one file into every directory, named after it.
- **Verify Checksums** also checks the file under the cursor against a checksum copied to the
  clipboard (with every method of that length, e.g. BLAKE3, SHA256 and SHA3-256 for 64 digits; the
  result names the one that matched), and files with a CRC32 in their names ("Show [1A2B3C4D].mkv").
  Several selected checksum files are checked together; checksum files in UTF-16 are read too.
- **Encode File**: "Lines per file" and "Bytes per file" split the output into parts (name.b01,
  name.u01, ...; the headers do not count), which Decode File joins again.
- **Decode File** reads BinHex 4.0 (.hqx, the data fork, with CRC checks) and yEnc (also in
  parts, checked with its size and CRC32).
- **Change Attributes**: the times are typed as date and time with letters as placeholders, as in
  TC: `yyyy-05-dd` only changes the month, `hh:10:ss` only the minutes (each file keeps its other
  parts); a time without seconds sets them to 0. "Load from file under cursor" takes the attributes
  and times of the file under the cursor in the source or target panel.
- **File comments follow the files** (Options > Copy/Delete, off by default as in TC): copying,
  moving, renaming and deleting carry the descript.ion comments along; the comments files
  themselves are not copied as files.

## 0.40.0 (2026-11-29): Find Files complete
- **Path masks** (TC 9+) in Find Files, "Only files of this type" of Copy/Move, Synchronize
  Directories and Select Group:
  - `sub\*.txt` finds text files in folders named "sub" anywhere, `\sub\*.txt` only in "sub"
    directly in the folder searched, and `**` stands for any number of folders
    (`dir1\**\dir2\*.dll`). In branch view and search results, Select Group matches the paths.
  - Folder names ending with `\` now work like TC's traverse filters: `*.txt sub\` takes the files
    of the folder searched and of every "sub" folder, `\sub\**\` those of "sub" with all its
    subfolders. `| \` leaves out the files of the folder searched itself, and in Find Files
    `| **\` leaves out folders in which nothing was found. A selected folder that the filter
    excludes is not copied and stays selected.
- **Text search inside archives**: with "Search archives", the files in archives are unpacked on
  the fly and searched (encrypted ones are skipped).
- **Office xml**: searches the text of Word, Excel and PowerPoint files, OpenOffice/LibreOffice
  documents and EPUB books instead of their compressed bytes (a separate encoding option, as in
  TC). **ASCII (DOS)** searches the DOS code page.
- In "Find text", `\t` finds a tab, `\n` a line break and `\\` a backslash (TC).
- **Only search in selected directories/files**: searches only the entries marked in the panel.
- **Search in found files (F2)**: the next search looks only at the results shown (folders
  among them are searched).
- **`<` and `>`** go back and forth between the results of the window's earlier searches.
- **List files** (`@list.txt` in "Search in") may now hold files, folders (searched within) and
  lines with their own masks (`c:\dir\*.txt *.doc`, `c:\dir\<regular expression`); relative lines
  start at the list file, and UTF-8 / UTF-16 files with a byte order mark are read correctly.
  "Current directory only" finds the listed entries themselves.
- The **Drives** button adds drives to "Search in" (or all of them).
- A saved search whose "Search for" or "Search in" starts with `>` keeps those fields when it is
  loaded (TC).

## 0.39.0 (2026-11-28): search filters
- **Saved searches as filters** (TC search filters): a saved search of Find Files (Load/Save page)
  can be used wherever a mask is typed, as `>Name`. The mask lists offer the saved searches.
  - **Select Group** (Num+ / Num-): selects the entries the search accepts (name, date, size,
    attributes, text, plugin fields).
  - **Copy / Move** "Only files of this type": copies only the files the search accepts (local
    copies; the search's place, depth, archives and "Everything" do not apply, as in TC).
  - **Synchronize Directories**: the mask field takes `>Name`, and TC's compare modes decide when
    the search judges the two sides differently: 1x (one side matches), 2x (both, or the only
    file), <- / -> (the left / right file must match), <+ / +>, and "!" for the files that do
    not match. Saved with the settings.
- **Related files in Select Group**: `*.jpg>*.cr2` also selects the .cr2 files that have a .jpg
  of the same name.

## 0.38.0 (2026-11-28): navigation and display details
- **Breadcrumb submenus**: the separators between the path parts open a menu of the
  subdirectories (the one after the last part: those of the current directory). **Alt+F11 /
  Alt+F12** open the breadcrumb bar of the left / right panel as TC does: a menu of the path parts,
  each with its subdirectories, and "Edit Path" (without breadcrumbs they edit the path, as before).
- **One shared drive button bar** (Show > Two Drive Button Bars off, or Options > Layout): one row
  of drive buttons above both panels that works for the active panel.
- **Sort methods** (Options > Display): besides alphabetical and natural sorting, TC's "strictly by
  numeric character code" (accented letters after Z) and "natural sorting by character code and
  numbers". Settings of earlier versions keep their choice.
- **Append \ to directory names** (Options > Display; / on macOS and Linux), alone or with the
  square brackets.
- `cm_OpenDriveByIndex` opens the n-th drive of the drive buttons (the number is the parameter).
- The directory tree (Alt+F10) has **Rescan (F5)**.

## 0.37.0 (2026-11-28): Lister code pages, position and regular expressions
- **Encoding menu** in the Lister (TC): ANSI and ASCII/DOS of the system, UTF-8, UTF-16 LE/BE,
  22 code pages (Central Europe, Cyrillic, Greek, Turkish, Hebrew, Arabic, Baltic, Vietnamese,
  Thai, the DOS code pages, Mac Roman, KOI8-R/U and ISO 8859 variants) and Japanese, Chinese and
  Korean where the system converts them (always on Windows); "Other Code Page..." takes a number.
  Searches use the chosen code page too.
- **ASCII/DOS mode** now shows DOS characters (box drawing, accented letters) on Windows; before,
  it fell back to Latin-1 there. It uses the system's DOS code page.
- **Position in percent** at the right of the Lister's menu bar (TC's "xxx%"): where the last
  visible line is; click it to jump to a position (decimals with a dot or comma).
- **Find**: "Whole words" and "Regular expression" (text and HTML modes); without a regular
  expression, `\t` stands for a tab and `\\` for a backslash (TC).
- The archive name encodings use the same code page tables (`tools/make_codepages.py` generates
  them from Python's codecs).

## 0.36.0 (2026-11-27): file operations complete
- **Overwrite dialog**: "Append" adds the source to the end of the existing file; More Options
  has "Compare by Content" (also Ctrl+F3), "Rename Existing Target File..." (the existing file
  gets a name you choose, then the copy takes its place) and "Rename older target files, skip
  newer". F3 shows the existing file in the Lister, Shift+F3 the one being copied. "Thumbnails"
  shows pictures of both files (remembered).
- **Rename each file separately**: Shift+F5 / Shift+F6 with several files offers this option in
  the dialog; you are then asked for a new name for every file (unchanged names are left out).
- **Related files** in "Only files of this type": `*.jpg>*.cr2` copies the .jpg files plus the
  .cr2 files that have a .jpg with the same name; `|**\` at the end leaves out folders that would
  stay empty.
- **Hidden and system files** (Windows) are confirmed before they are overwritten or deleted
  permanently, like read-only files (Options > Operation: "Overwriting/deleting read-only, hidden
  or system files"). Overwriting such a file used to fail with "access denied"; now it works.
- **Drag and drop with Ctrl+Shift** (Command+Option on macOS) creates links to the dropped files:
  shortcuts on Windows, symbolic links elsewhere.
- Progress window: click the counters to see what remains instead of what is done; the full
  names of the current files appear when hovering over them.

## 0.35.5 (2026-11-27): panels no longer jump back after operations
- **A panel no longer returns to the previous directory** when a file operation (copy, pack,
  delete, ...) finishes just after you opened another directory: the refresh at the end of the
  operation now reads the directory being opened instead of the one shown before. The same applies
  to Reread (Ctrl+R) pressed while a directory is still loading.

## 0.35.4 (2026-11-27): no access token for updates
- **The "GitHub access token" field is gone** from Options > Misc: the releases are public, so the
  update check and one-click update always ask GitHub anonymously. A token saved by 0.35.0 - 0.35.3
  is deleted from the settings file the next time the options are saved.
- Help > Check for Updates says "none has been published yet" when GitHub finds no release, without
  the hints about tokens and private repositories.

## 0.35.3 (2026-11-27): releases in a public repository
- **Releases are published in the public repository
  [Orthrus-FM-Releases](https://github.com/ericgur/Orthrus-FM-Releases)**, which holds the
  packages, the user guide (the README) and the license; the source repository stays private. The update
  check (Help > Check for Updates and the automatic one) reads the latest release there, so it
  works without a GitHub account or access token, and copies can be shared with testers.
  Versions up to 0.35.2 look in the private source repository: install 0.35.3 by hand once.
- Help (F1), Help > Visit Homepage, the About box and the packages' homepage (installer, .deb,
  Linux desktop metadata) lead to the public repository too.
- Development: `tools/publish_release.sh` publishes the packages built by
  `tools/release_packages.sh` there (with the user guide generated from the README by
  `tools/public_docs.py`) and checks that the release is visible without logging in.

## 0.35.2 (2026-11-27): installer updates without questions
- **Updating with the Windows installer asks nothing**: run over an existing installation, it
  skips the license, folder, desktop icon and "Ready to Install" pages (the installation's folder
  and desktop icon choice are kept) and closes a running Orthrus-FM without the "applications are
  using files" question. Its last page says "Orthrus-FM has been updated to version X" and offers
  to start it. A first installation shows its pages as before, now with "Launch Orthrus-FM" at the
  end.
- **Logging off, or an installer closing the program** (the Windows Restart Manager), saves the
  state (panels, tabs, histories) before the program ends, also when the window gets no close
  event. While file operations or background transfers run, the program refuses to end, so they
  are not cut off.
- Building the Windows packages no longer prints CMake's "Invalid escape sequence" warning.
- Development: the dev branch of a step is pushed together with `main` and the version tag, after
  the squash merge (it keeps the step's individual commits).

## 0.35.1 (2026-11-27): default column widths and window size
- **Compact default column widths** (they are not saved, so every start uses them): one letter
  of padding instead of two, sizes up to 9.3 GB instead of 931 GB, the platform's attributes
  ("rahs" on Windows instead of the Unix "rwxrwxrwx"), and never narrower than the column title.
  In a 1100 pixel window the Name column now gets about twice the room (on Linux it could be
  squeezed to nothing).
- **Larger first window** on big screens: 85% of the screen, up to 1400 x 900 (small screens keep
  1100 x 720); a saved window position and size still win.
- Size and Date columns are measured with the font's widest digit (macOS fonts have proportional
  digits, which cut some dates off); the sort triangle is at least 11 pixels, also on macOS, whose
  style reserves only 6.

## 0.35.0 (2026-11-27): Enter starts, extensions after names, update token, smaller Linux package
- **Enter starts** the operation in the F5/F6 Copy/Move dialog again: Qt's inline completion
  replaced the selected target with the newest history entry instead. The same fix applies to the
  other history fields (Find Files, Synchronize Directories, New Connection, Split File).
- **Multi-Rename Tool**: Start! is the default button, so Enter in a field renames the files; the
  tool closes after a successful run (Undo stays available the next time it is opened).
- **Extensions directly after the name** (Options > Display, TC's "Show file extensions: directly
  after filename"): the Full view shows "name.ext" in the Name column; the Ext column stays empty
  but its header still sorts by extension.
- **Larger sort indicator** in the column header: a filled triangle twice the size of the style's
  (the Windows 11 style draws a 6 pixel chevron), in light and dark mode and after theme changes.
- **Update check of a private repository**: GitHub answers 404 for the releases of a private
  repository unless the request has a token, which the check reported as "no release published".
  It now says so, and Options > Misc has a **GitHub access token** (stored obfuscated, never
  exported) that the check and the download use; 401 (token rejected) gets its own message.
- **Linux package about a third smaller** (zip 58 MB -> 40 MB, setup script 58 MB -> 28 MB,
  installed 153 MB -> 101 MB): the bundling script follows only the libraries each file needs
  directly and leaves GLib, the GTK stack (the GTK theme uses the desktop's own GTK), HarfBuzz,
  CUPS and libproxy (whose backend brought libcurl, GnuTLS, OpenSSL, LDAP and Kerberos) to the
  system; the unused Vulkan display platform plugin (libinput, libudev) is gone, the program is
  stripped and the setup script carries a tar.xz. CUPS printers now work in the portable build
  (Qt's CUPS print support plugin is included). ICU (40 MB, Qt's text support) remains the main
  difference to Windows and macOS, which have ICU built in. The setup script names missing system
  libraries.
- macOS keyboard: the owner confirmed that TigerVNC sends the PC Alt key as Command and Ctrl as
  Control, which is the default layout since 0.31.0.

## 0.34.1 (2026-11-27): release script fixes
- 0.34.0 is the first version published as a GitHub release with packages for all platforms.
  Note: the update check reads releases anonymously, so it sees them only while the repository
  is public.
- `tools/release_packages.sh` works as documented: it runs `package.bat` by its full path (and
  keeps cmd's `/c` when MSYS path conversion is off), sends the tag to the Mac as a git bundle
  instead of fetching it from GitHub, and no longer stops on the Mac's zsh when there are no old
  packages to remove. The `/release` skill also checks the release the way installed copies see it.

## 0.34.0 (2026-11-27): updates
- **Automatic update check** every 7 days (Options > Misc, 0 = only on request; the check runs
  a few seconds after the start and stays quiet when offline or up to date). A new version is
  offered with **Update Now**, Release Page, Skip This Version and Later.
- **One-click update**: Update Now downloads the portable package of the platform from the GitHub
  release, unpacks it, closes Orthrus-FM, puts the new version in place (the program folder on
  Windows and in the portable Linux build, the app bundle on macOS; a portable `OrthrusFM.ini`
  stays) and starts it again. Copies that cannot update themselves (a .deb, a build, a folder
  without write access) open the release page instead.
- The **Copy/Move dialog** (F5/F6) shows the size and the number of selected files and folders
  next to "Only files of this type", as TC does, and has TC's **Tree** button to pick the target
  directory from the directory tree.

## 0.33.0 (2026-11-27): documentation, packages and releases
- **README** rewritten for users: installing (portable packages and installers per platform,
  first start of unsigned downloads), everyday use, settings and a feature overview; the history
  of the versions moved into this **CHANGELOG**.
- **DEVELOPMENT.md**: requirements, setting up a build from scratch on Windows, macOS and Linux,
  building and testing, code rules, the workflow with its merge gate (clean compilation and all
  tests on every platform) and a version tag for every merge into main, and how releases are made.
- **Packages for every platform**, each portable (nothing else to install) and with an installer:
  Windows zip and a per-user Inno Setup installer (no administrator rights, Start menu entry,
  uninstaller); macOS zip of the app, .dmg and .pkg; Linux zip with Qt and its libraries bundled
  and a setup script that installs it for the user (or system-wide as root) with a menu entry.
  `./package.sh deb` still builds a .deb that uses the distribution's Qt.
- `tools/release_packages.sh` builds the packages of a tagged version on all three platforms from
  Windows; the `/release` skill for Claude Code runs the whole release.

## 0.32.0 (2026-11-27): settings transfer, Options search and themes
- **Export and import settings** (Configuration > Export Settings / Import Settings) to carry
  them to other computers and platforms: colors and fonts, options, custom columns and view
  modes, redefined hotkeys and saved Multi-Rename/search/sync settings by default; directory
  hotlist, user commands and Start menu, associations, FTP connections (without passwords) and
  plugins on request. Window positions, panel paths, tabs and histories stay on each computer.
  An import replaces the chosen categories and applies at once.
- The same from the **command line**, for automation:
  `OrthrusFM --export-settings file.ini [--settings-categories colors,hotkeys|all]` and
  `OrthrusFM --import-settings file.ini [--settings-categories ...]` (with `/I=` for another
  settings file); exit code 0 on success, 1 on an error, 2 for an unknown category.
- **Search in the Options dialog**: the field above the page list hides the pages without a
  matching option and marks the matching options.
- **Reset Page** in the Options dialog sets the options of the shown page to their defaults.
- **Theme** (Options > Colors): the native look, or the **Orthrus look** with its own light and
  dark colors on Qt's Fusion style, the same on every platform. It is the default on Linux, where
  many desktops cannot switch Qt between light and dark, so "Light", "Dark" and "Follow system"
  work there now.

## 0.31.0 (2026-11-27): keyboard, quick filter and Multi-Rename layout
- **macOS keyboard** (Options > Misc, from the next start): no default key needs the Option key.
  The default places TC's keys as on a PC keyboard (and as VNC viewers send them): **Ctrl is
  Control (⌃) and Alt is Command (⌘)**, so Alt+F1 is ⌘F1 and Ctrl+C is ⌃C; ⌘Q still quits.
  Alternatives: Ctrl = ⌘ with Alt = ⌃⌘, Alt = ⌃, or Alt = ⌥ (Qt's mapping). Menus, tooltips, the
  function key bar and the quick search follow the choice.
- **Ctrl+Shift+Up** copies the name under the cursor to the clipboard, **Ctrl+Alt+Shift+Up** its
  base name without extension (`report.final.txt` -> `report.final`); `om_CopyNameToClip` and
  `om_CopyBaseNameToClip`, also in the Mark menu. TC's Ctrl+Shift+Up (open the directory in a new
  tab of the other panel) keeps its command without a default key.
- The **quick filter is sticky**: once switched on (Filter button or Ctrl+S), every quick search
  filters the list until it is switched off; the state is saved (Options > Quick Search).
- **Right-button marking**: holding the right button opens the context menu after 2.5 s (a small
  progress bar shows the time; Options > Operation sets it), the keyboard menu key works too.
- "Alt+letters" quick search never takes a key that belongs to a command.
- The **Multi-Rename Tool** is laid out like TC's: placeholder buttons with names ("[N] Name",
  "[YMD] Date", ...), "+" and "#" menus with less used fields, upper/lowercase below search &
  replace, "F2 Load/save settings" below the counter, Ext. and Location columns and a status line
  with Start!, Undo, Result list and Close.

## 0.30.1 (2026-11-26): fixes
- The file lists use a **12 point font** by default (the system's 9 points on Windows were too
  small); a font chosen in Options > Font is used as it is.
- macOS: **folder tabs** are drawn from the palette, so their titles are readable in dark mode.
- Windows: **Delete** in Explorer's context menu runs Orthrus-FM's delete, with its confirmations
  (also for non-empty folders) instead of Explorer's silent move to the recycle bin; Shift
  deletes permanently, as with Shift+F8.

## 0.30.0 (2026-11-26): packaging
- **Packages** built with `package.bat` / `./package.sh` (CMake's CPack) into `dist/`: on
  Windows a zip of the program with the Qt runtime, plus an installer when Inno Setup 6 is
  installed; on macOS a drag-and-drop `.dmg` with the ad-hoc signed `OrthrusFM.app`; on Linux a
  `.deb` with a desktop entry, icon and AppStream metadata, depending on the distribution's Qt.
- **Portable use**: an `OrthrusFM.ini` next to the program keeps the settings there instead of
  in the user profile (like a portable Total Commander); `/I=` still takes precedence.
- Release notes with the first-start notes for unsigned downloads.

## 0.29.0 (2026-11-26): localization
- The user interface is available in **German, French, Spanish, Hebrew, Japanese, Traditional
  Chinese and Simplified Chinese** besides English. Hebrew uses a right-to-left layout (file
  names, dates and sizes keep their own reading order).
- **Language page** (Configuration > Options > Language, `cm_LanguageConfig`): "System language"
  (the default: the first supported language of the operating system, else English) or one of
  the languages; like TC, the new language is used from the next start. `OPENLANGUAGEFILE` in
  buttons and user commands takes a language code or the path of a compiled translation (.qm).
- Qt's own texts (standard buttons, file dialogs) are translated too where Qt ships the language.

## 0.28.0 (2026-11-26): appearance
- **Colors** (Configuration > Options > Colors, `cm_ColorConfig`), each with "Default" for the
  system's: file list text, background, **background 2** for every second line, cursor and cursor
  text, **inverted cursor** (a bar, or TC's dotted frame) and **inverted selection** (marked files
  as bars in the mark color); path headers of the active and the inactive panel; Lister text and
  background; tooltip (hint) text and background. View modes still override the backgrounds.
- **Fonts** (Options > Font, `cm_FontConfig`): besides the file list font, a **main window font**
  (menus, bars, path headers, command line) and a **dialog font** (dialogs and the other windows).

## 0.27.1 (2026-11-26): fixes
- Deleting a non-empty folder to the trash asks first, like deleting it directly (option
  "Confirm deleting non-empty folders").
- macOS: folder tab titles keep the system's colors (readable in dark mode); key names in tooltips,
  options and the function key bar use the Mac symbols (⌘ ⌥ ⇧); quick search in the
  "Alt+letters" mode also works with the Control key, since Option+E/U/I/N type accents.
- The Multi-Rename Tool is arranged like TC's: file name mask, extension, search & replace, and
  upper/lowercase with the counter side by side above the list.

## 0.27.0 (2026-11-26): misc tools
- **Ignore list** (Options > Ignore List, `cm_IgnoreConfig`; on/off with `cm_SwitchIgnoreList`):
  listed names and paths are not shown, copied (also in subfolders), counted or synchronized.
  TC syntax: names with wildcards (several per line), full paths, `\name` below the root of every
  drive, `\*\` for any folders, a trailing `\` for folders only, `*:` / `plugin:` / `FTP:` /
  `FTP:server:` prefixes.
- **Log file** of file operations (Options > Log File, `cm_LogConfig`): copy/move/rename, delete,
  folders, unpack, in TC's line format (`26.11.2026 14:03:12: Copy(OK): source -> target`), with
  rotation every day or by size and a limit of kept copies.
- **Directory history** options (Options > History, `cm_HistoryConfig`): saved on exit as
  `[LeftHistory]`/`[RightHistory]` and restored at start, maximum saved and shown;
  `cm_ConfigSaveDirHistory` saves it now.
- **Save details to file**: `cm_SaveDetailsToFile` and `cm_SaveHdrDetailsToFile` (UTF-8, ANSI and
  Unicode variants) write the shown columns of the selected entries.
- **Printing**: Files > Print > file list (`cm_PrintDir`) and with subdirectories
  (`cm_PrintDirSub`) with a print preview and a header with directory, date, time and pages;
  **Ctrl+F9** prints the file under the cursor (the associated program on Windows, otherwise
  text and pictures directly); the Lister prints with **Ctrl+P**.
- **Help**: F1 opens the documentation, `cm_Keyboard` lists the keys of all commands (with a
  filter), visit homepage, **check for updates** (asks GitHub for the latest release; only when
  chosen).

## 0.26.0 (2026-11-26): platform integration
- **Command line parameters** (TC syntax; on macOS and Linux the switches start with `-`):
  `[left [right]]`, `/L=` `/R=`, `/O` (pass to the running copy; `/O=0` never start a new one),
  `/N` (new copy), `/T` and `/B` (new tabs, in the background), `/S` (source/target instead of
  left/right), `/P` (parent with the cursor on the name), `/A` (archives as files), `/P=L|R`
  (active panel), `/M=0|1|2` (light/auto/dark), `/I=file.ini` (another settings file), `/D=n`
  (delay); paths can be `FTPOPEN:name`, `LOADLIST:file` and `.tab` files. Tools without the main
  window: `/S=L[:AT1..7V F] file` (Lister), `/S=C file1 file2` (compare), `/S=F path` (Find
  Files), `/S=S[:[=]profile] left right` (Synchronize dirs).
- **Allow only one copy** and **move to the system tray when minimized** (Options > Operation):
  a second start hands its command line to the running copy (local socket per user and
  settings file) and brings it to the front.
- **Explorer's context menu** (Windows, option): right click and Shift+F10 show the shell's menu of
  the selected files with Orthrus-FM's own menu as a submenu; on empty space the folder's menu
  with "New" and "Paste"; Shift adds the extended commands. Drive context menu
  (`cm_DriveContextMenu`), Windows share dialog (`cm_ModernShare`), run as another user
  (`cm_OpenAsUser`).
- **Network** (Windows, Net menu): map and disconnect network drives, share/unshare a folder (its
  Sharing page), show a server's shares including administrative ones (`\\server` lists them),
  who opened a file over the network (administrators). **NTFS security**: permissions, auditing
  and owner open the Security page.
- **Trash in a panel** (Windows recycle bin, Linux freedesktop.org trash; Commands > Trash):
  deleted entries with their deletion time; F5 copies out, F6 moves out, F8 deletes for good,
  **Restore from Trash** (`om_RestoreFromTrash`, also in the context menu) moves them back.
- **"Everything" searches** (Windows, voidtools' Everything must be running): a Find Files mask
  starting with `ev:` passes the rest to Everything, `ed:` limits it to the "Search in" folders;
  size, date, attribute, text and plugin conditions still apply.
- Special folders: Fonts in the panel, Control Panel, Printers and Network in Explorer.

## 0.25.0 (2026-11-26): plugins II (file system and Lister plugins)
- **File system plugins (.wfx)**: Options > Plugins adds them under the plugin's root name
  (TC `[FileSystemPlugins]`, `fsplugin.ini` next to the settings). They appear in the drive menu
  (Alt+F1/F2) and open as panel paths `wfx://Plugin name/dir`: browse, F3/F4 and Enter (downloaded
  to a temporary file; plugin "open" verbs, links to other plugin folders), F5/F6 in both
  directions and between two plugins, F7, F8, Shift+F6 and Synchronize dirs, like FTP servers. The
  plugins' questions (user name, password, ...) are dialogs; the disconnect button calls the
  plugin's disconnect command.
- **Lister plugins (.wlx, Windows)**: Options > Plugins adds them (TC `[ListerPlugins]` with
  detect strings, `lsplugin.ini`). The Lister (F3) and the quick view (Ctrl+Q) ask the first
  plugin whose detect string matches and embed its window; the find bar, Ctrl+C and Ctrl+A go to
  the plugin, keys 1-7 switch back to the built-in views.
- **Install from a plugin archive**: Enter on an archive with a `pluginst.inf` (TC format: type,
  file, file64, defaultdir, defaultextension, description) offers to install the plugin into
  `plugins/<type>/<dir>` next to the settings file and registers it (packer plugins with their
  default extensions); "No" opens the archive as usual.
- **Unload plugins** (`cm_UnloadPlugins`) releases all loaded plugins; they load again on use.

## 0.24.0 (2026-11-26): plugins I (packer and content plugins)
- **Total Commander plugins**: Orthrus-FM loads TC's plugin interface itself (our own headers,
  written from the public plugin guides): 64-bit TC plugin DLLs on Windows, and Double Commander
  style `.so`/`.dylib` plugins on Linux and macOS. **Configuration > Options > Plugins**
  (`cm_PluginsConfig`) adds, removes and configures them; settings use TC's `[PackerPlugins]`
  (`ext=flags,path`) and `[ContentPlugins]` (`N=path`, `N_detect=`) layout, and plugins get
  `pkplugin.ini` / `contplug.ini` next to the settings file.
- **Packer plugins (.wcx)**: archives of the assigned extensions open with Enter (or Ctrl+PgDn;
  plugins that recognize archives by content too) and work like built-in archives: browse, F3,
  F5/F6 out of them, Alt+F9, test, find files in them. With a plugin that can write archives:
  **Alt+F5** offers its format in the Pack dialog (also `ext:` prefixes and separate archives),
  F5 into such an archive adds files, F8 deletes, F7 creates folders. A plugin assigned to an
  extension wins over the built-in formats, as in TC.
- **Content plugins (.wdx)**: their fields appear in **custom columns** (`[=plugin.field.unit]`,
  values are fetched in the background and sort as numbers or dates), in **Find Files** (new
  "Plugins" page: conditions with =, !=, <, >, contains, regex, ... combined with AND or OR, saved
  with the search) and in the **Multi-Rename Tool** (`[=plugin.field]`, also `[=tc.field]`).
  Detect strings (`EXT="MP3" | [0]=255 & FIND("ID3")`) decide which files a plugin sees.
- Field menus list the plugins' fields and units (column editor, Multi-Rename, Find Files).

## 0.23.0 (2026-11-25): FTP, SFTP and the background transfer manager
- **FTP and SFTP in the panels** (menu "Net"): a panel shows a directory on a server like a local
  one (`ftp://user@host/dir`, also typed in the path editor or with `cd`); open connections are
  listed in the drive menu. **FTP**, **FTP over TLS** (explicit, `ftpes://`), **FTPS** (implicit,
  `ftps://`) and **SFTP** (`sftp://`, built in: password, private key or SSH agent; unknown host
  keys are remembered in `known_hosts` next to the settings, changed keys refused). Listings in
  Unix, Windows/IIS and MLSD format; IPv6 addresses (`[::1]:21`).
- **Connect** (Ctrl+F, `cm_FtpConnect`): saved connections with name, protocol, host and port,
  user, password (saved only on request, obfuscated), remote and local directory (for the other
  panel), passive mode, transfer mode, hidden files, certificate check and private key; new,
  duplicate, edit, delete. **New connection** (Ctrl+N, `cm_FtpNew`): a host name or URL with a
  history; web addresses (`http://`, `https://`) are downloaded instead. A missing password is
  asked for; the login directory is found in the background. **Disconnect** (Ctrl+Shift+F) returns
  the panel to its last local directory and offers to save connections opened by URL.
  `FTPOPEN name` opens a saved connection (buttons, menus, command line).
- **File operations on servers**: F5/F6 download, upload and copy between two servers (moves on
  one server are renames), Shift+F5/F6, F7 (several levels), F8 (recursive), Shift+F6, conflicts
  and errors as for local files; drag and drop or paste onto a server uploads. F3, Enter and
  Alt+Enter work on server files (downloaded to a temporary copy); **F4** edits a copy and uploads
  it after a question when it was saved. `cm_FtpResumeDownload` continues partial downloads.
- **Transfer mode** (Ctrl+Shift+M): binary, text (ASCII) or automatic by file type;
  `cm_FtpHiddenFiles` lists hidden files (`LIST -a`); `cm_FtpAbort` stops running transfers.
- **Command line on a server**: `cd dir` changes the server directory (`cd /`, `cd ..`, a URL),
  `md` creates directories, anything else is sent to the server and the reply is shown (e.g.
  `SITE CHMOD 644 file`, or SFTP's `chmod 644 /path`).
- **Background transfer manager** (`cm_OpenTransferManager`): a queue of downloads, uploads,
  copies and moves that runs one after the other while you keep working; **F2 Queue** in the
  copy dialog adds a job; "+" adds a URL or the selected files (download, copy, move), Ctrl+V
  pastes URLs, "-" removes entries or aborts the running one, Up/Down reorder, **Pause** and a
  **speed limit** (KB/s, also for local copies). Progress of the file and the job with speed.
- **Download lists** (TC format): `cm_FtpAddToList` adds the selected server files to a list,
  `cm_FtpDownloadList` queues a list: URLs (to the target panel or `-> destination`),
  `put:local -> ftp://...`, `copy:`/`move:` `a -> b`, `sleep:ms`, `header: Name: value`.
- **Synchronize with FTP**: Synchronize directories (`cm_FileSync`) works with a server on
  either side: compare (also by content, which downloads), copy in both directions and delete.
  Uploaded files get the time the server reports, so both sides compare equal afterwards (TC).
- **Options > FTP**: default transfer mode, passive mode, hidden files, the panel new
  connections open in, connect timeout, all transfers in the background, the download list file.
- The progress dialog shows the transfer **speed**; libcurl, libssh2 and OpenSSL come from vcpkg.

## 0.22.0 (2026-11-25): button bars and user commands
- **Button bars**: a horizontal bar below the menu and a **vertical bar** in the separator
  between the panels (Configuration > Screen Layout, `cm_VisButtonBar`, `cm_VisButtonBar2`).
  Bars are Total Commander **.bar files** (`default.bar` / `vertical.bar` next to the settings
  file, or any file chosen in Options > Layout); TC's own bars can be used as they are. Buttons
  run internal commands (by name or TC number), several commands at once (`cd "x",cm_SelectAll,
  CM_WAIT 500,cm_Copy`), user commands, programs and documents with parameters, and **sub-bars**
  (a .bar file as command: switches the bar, or opens it as a menu with "minimized"/Shift).
  Right-click: change or delete a button, edit the whole bar (`cm_ButtonConfig`,
  `cm_ButtonConfig2`: add, separator, line break, sub-bar, move with Shift+arrows), hide the bar.
  Files dropped onto a program button are passed to it; **Shift+drop** adds them as buttons.
  **Alt+Shift+F11 / Alt+Shift+F12** use a bar with the keyboard. Icons: icon files (.ico, .png,
  .svg), program icons (Windows: also `file.exe,3`), theme icons for common commands, otherwise
  a tile with the command's initials; `cm_ReloadBarIcons`.
- **Parameters** as in TC: `%P %N %T %M %O %E`, selections `%S %R %P%S %T%R` (also `%S3`,
  `%S+2-4`, `%S-1`, `"before%Safter"`), `%C1 %C2` (compare files), `%B %BT %B- %B+` (directory
  names), list files `%L %F %UL %UF %WL %WF` (with `%a`, `%y`, `%Y`), `%Q` (no automatic
  quotes), `%X`/`%x` (left/right), `%|VAR|`, substrings `%N:~0,5`, `?` (edit before starting),
  start path, run minimized/maximized.
- **Commands with parameters**: `CD` (with masks; the start path goes to the other panel),
  `SELECTFILES[DBULRTS]`, `OPENBAR[1|2]`, `OPENBARMENU`, `OPENTABS`/`APPENDTABS[L|R]`,
  `SAVETABS[2][L|R]`, `SAVESELECTION[A|W]`, `SAVEDETAILS[H][A|W]`, `LOADSELECTION`, `LOADLIST[0]`,
  `OPENCUSTOMVIEW[LRSTB]`, `SYNCOPEN [=]name`, `LOADSEARCH [=|==]name`, `MULTIRENAME [=|==]name`
  or `<UNDO>`, `ZIPFROMLIST`, `CM_WAIT`; and optional parameters of internal commands, e.g.
  `cm_SrcViewModeList 2` (or a name), `cm_100Percent 60`, `cm_50Percent -10`, `cm_Select 5`,
  `cm_GoToFirstFile 1`, `cm_SrcBySize 2`, `cm_SrcNegOrder 1`, `cm_SrcOpenDrives D`,
  `cm_List file`, `cm_QuickFilter 1`, `cm_MkDir /N="a|b" /G`. They work on buttons, in menus,
  the Start menu and on the **command line** (`cm_...`, `em_...` with parameters).
- **User commands** (`em_*`): named commands with program, parameters, start path, icon and
  tooltip, usable like internal commands (buttons, menus, hotkeys, command line). Words after the
  name are passed on (`%A`, `%A1`, `%A2+`, ... in their parameters). Created and edited in the
  **command browser**, which also imports TC's usercmd.ini.
- **Command browser** (`cm_CommandBrowser`, also "..." next to every command field): all
  commands by category with TC number, hotkeys and description, a filter, Ctrl+C copies the name;
  the "User commands" page creates, copies, edits and deletes `em_` commands.
- **Start menu** (menu "Start", `cm_ChangeStartMenu`): items with commands, separators and
  submenus, each item with an optional hotkey; `cm_UserMenu1..n` run item n.
- **Hotkeys** (Configuration > Options > Misc): redefine the key of any internal or user command
  (or remove a key), see which command has a key, import TC's `[Shortcuts]` from a wincmd.ini.
- **Main menu file**: the main menu can be replaced by a TC `.mnu` file (`POPUP`, `MENUITEM`,
  `STARTMENU`; unknown commands are left out); the built-in menu is used otherwise.

## 0.21.0 (2026-11-25): custom columns and view modes
- **Custom columns views** (Configuration > Custom Columns): any number of named views with
  columns made of fields like `[=tc.size.K] KB`, `[=tc.writedate.Y-M-D]`, `[=tc.creationdate]`,
  `[=tc.comment]`, parts (`[=tc.name:1-8]`) and prefixes/suffixes shown only with a value. The
  "Field..." button lists the fields. **Shift+F1** shows the menu of views; the views can be
  sorted by their columns (numbers and dates compare as such). Next/previous view commands.
- **View modes** (Configuration > View Modes): a columns view, sort order, panel background
  (also for every second line) and tab color under a name; chosen from Show > View Mode or
  switched **automatically** by rules: directory paths (`C:\Photos\*`) or a share of file types
  (at least 60 % `*.jpg *.png`). When no rule matches any more, the previous view comes back.

## 0.20.0 (2026-11-25): thumbnails, comments and trees
- **Ctrl+Shift+F1** shows thumbnails (preview pictures loaded in the background); Zoom In/Out
  change their size, "Reload Thumbnails" loads the selected ones again.
- **Ctrl+Shift+F2** shows the Comments view (name and descript.ion comment); **Ctrl+Z** edits the
  comment of the file under the cursor (also multi-line, in TC's descript.ion format).
- **Ctrl+F8** shows a directory tree instead of the file list; the other panel shows the files of
  the directory chosen in it.
- **Ctrl+Shift+F8** cycles through one separate tree (for the active panel), two separate trees
  (one per panel) and none; Show > Separate Tree has the three states.
- File tips: hovering over a file shows its size, date and comment (Configuration > Display, or
  "File Tips" to switch them; "Show File Tip" shows the tip of the file under the cursor).
- Links and shortcuts get TC's arrow on their icons ("Icon Overlays" switches it; "Reload Icons").

## 0.19.0 (2026-11-25): archives, pack and change
- **Alt+F5** packs the selection (**Alt+Shift+F5** moves it into the archive): ZIP, 7z, tar, tgz,
  tbz, txz, tzst, or a single file as gz/bz2/xz/zst; compression level 0-9, path names,
  recursion, move to archive, one archive per file/folder (optionally without the folder itself),
  and ZIP encryption (AES-256 where the system offers it, otherwise ZIP 2.0). The target accepts
  TC's "zip:" style prefixes and a folder inside the archive ("C:\a.zip\docs").
- Archives can be changed like folders: **F5/F6 into an archive**, paste or drop files on it,
  **F6 out of an archive**, **F8** deletes, **F7** creates folders, **Shift+F6** renames, copying
  from one archive into another works too. ZIP, 7z and tar archives can be changed; an archive is
  replaced only once its new copy is complete.
- **F4** on a file in an archive opens an unpacked copy in the editor; when it is saved, Orthrus
  offers to pack it back.
- **ZIPFROMLIST** *archive listfile* [-m] [-0..-9] in the command line packs the listed files.

## 0.18.0 (2026-11-25): archives, browse and unpack
- **Enter** opens archives like directories: ZIP, 7z, RAR, tar (also .tgz, .tar.bz2, .tar.xz,
  .tar.zst), CAB, ISO, LZH, cpio, xar, deb/ar, rpm, and single compressed files (.gz, .bz2, .xz,
  .zst, .lz4), which show the one file inside. **Ctrl+PgDn** opens any file as an archive.
  Archives inside archives open too; going up leaves the archive with the cursor on it.
- **F5** in an archive unpacks the selection (with or without the stored paths, overwrite or
  ask), with the usual progress, pause, cancel and overwrite dialogs.
- **Alt+F9** (also Alt+F6) unpacks the selected archives, or files of the open archive: target,
  files to unpack (mask), name encoding, paths, overwrite, one subdirectory per archive.
- **Alt+Shift+F9** tests archives (reads all data and checks the CRCs) and lists the results.
- **Enter / F3** on a file in an archive unpacks it to a temporary directory and opens or views it.
- Encrypted ZIP and 7z entries ask for the password.
- **Files > Archive Name Encoding**: decode names of old ZIP files with a DOS or Windows code page
  (437, 850, 852, 866, 1250, 1251, 1252) or UTF-8.
- **Alt+Enter** in an archive shows the stored information (path, size, date, permissions,
  encryption, format); on `..` it shows the archive's totals.
- **Find Files** has a "Search archives" option (names, sizes, dates; not text).

## 0.17.0 (2026-11-25): file tools
- **Files > Change Attributes**: tri-state boxes for the Windows attributes (archive, read-only,
  hidden, system) or the Unix permissions (checked sets, unchecked clears, gray keeps), recursion
  into directories, and new modified/created/accessed times.
- **Alt+Enter** shows the properties (Explorer's property sheet on Windows, an own window
  elsewhere); **Version Information** reads the version resource of Windows programs.
- **Ctrl+Shift+F5** creates shortcuts (Windows) or symbolic links (macOS, Linux) of the selection
  in the target directory.
- **Split File** into parts `name.001`, `name.002`, ... with TC's `.crc` file; **Combine Files**
  joins them (also Unix `split` parts) and checks the CRC.
- **Encode/Decode File**: MIME (Base64), UUE and XXE, decoding also from several parts.
- **Create Checksum Files** (CRC32/SFV, MD5, SHA1, SHA256, SHA512, SHA3; one file for all or one
  per file, Windows or Unix format) and **Verify Checksums** with a result list.
- The tools run in the background with a progress window and Cancel.
- **Commands > System Information** and **Volume Label** (Windows).

## 0.16.0 (2026-11-25): compare by content
- **Files > Compare By Content** compares two files side by side: the two marked files, the
  marked file and the one marked in the other panel, or the file under the cursor and the file
  with the same name in the other panel (as in TC). Double-clicking a pair in the Synchronize
  window does the same.
- Text files are compared line by line (unique lines anchor the comparison, so moved blocks and
  large files work well); changed lines are paired, missing lines leave gaps, and the differing
  characters are highlighted. Binary files are shown as hex rows (8/16/24/32 bytes).
- **Alt+Down / Alt+Up** jump to the next/previous difference; "only differences" hides equal
  lines except for a number of context lines; case sensitivity, "ignore repeated spaces" and the
  encoding of each side can be changed; **Ctrl+F / F3** find text in both files; **Ctrl+U** swaps
  the sides; **F9** toggles the two-line list of the current row.
- **F6** edit mode: **Copy ->** / **Copy <-** copy a difference (or the selected rows) to the other
  file, **Ctrl+Z** undoes, **Ctrl+S** saves (keeping encoding, byte order mark and line ends).
- An external compare program can be configured (Options > Viewer/Editor, `%1 %2`);
  "Compare by content (internal tool)" always uses the built-in one.

## 0.15.0 (2026-11-25): synchronize directories
- **Commands > Synchronize Dirs** compares the directories of both panels, including
  subdirectories, and lists every file side by side with a direction: copy left to right,
  copy right to left, equal, or different.
- Options: subdirectories, compare by content, ignore the date (same size counts as equal),
  asymmetric (the right side becomes a copy of the left; extra files there are deleted), empty
  directories, a file mask (`*.cpp *.h | build\`) and "only selected" (the names marked in the
  main window).
- Show buttons hide entries by result (Ctrl+Shift+L/E/N/R/D/S); clicking the middle column or
  pressing Space changes the direction; the context menu sets, removes or reverses it; F3 views
  the files.
- **Synchronize** copies the shown entries (keeping file times), deletes in asymmetric mode,
  shows progress and compares again. Directories and options can be saved as named profiles.
- Start directories can be given on the command line: `OrthrusFM <left> <right>` (on Windows
  also TC's `/L=path /R=path`).

## 0.14.0 (2026-11-25): compare directories and branch view
- **Shift+F2** compares the directories of both panels: newer files and files missing on the
  other side are marked (times within 2 seconds count as equal, as on FAT drives). Variants also
  mark subdirectories missing on the other side, or show only the marked entries ("Mark newer,
  hide same"; Mark menu).
- **Ctrl+B** (branch view) lists all files of the current directory and its subdirectories with
  their relative paths, read in the background (**Esc** cancels); all file commands work on them.
  **Ctrl+B** again goes to the directory of the file under the cursor. **Ctrl+Shift+B** lists the
  marked files and the files in the marked directories.
- **Ctrl+L** calculates the space of the selection (files, folders, total size).

## 0.13.0 (2026-11-25): Multi-Rename Tool
- **Ctrl+M** renames the marked files and folders with Total Commander's mask language, previewed
  live: `[N]` name, `[E]` extension, `[A]` full name, ranges such as `[N2-5]`, `[N2,5]`, `[N-8,5]`,
  `[N2--5]`, `[N02-9]` (zero fill), `[P]` / `[G]` / `[B0]`..`[B9]` / `[B+0]`.. parent directories,
  `[S]` size, `[C]` counter (`[C10+5:3]`, `[C+1/100]`, `[Caa+1]`, `[C:a]`), `[c]`, date and time
  (`[YMD]`, `[hms]`, `[y]`, `[H]`, `[i]`, `[v]`, `[d]`, `[t]`) from the file time, the opening time
  or the last change (`[T1]`..`[T3]`, offsets like `[T1+60m]`), case switches (`[U]`, `[L]`,
  `[F]`, `[f]`, `[n]`), `[I]` (folders without extension), `[X]` clipboard, `[%VAR%]` environment
  variables, `[u]`, `[[]` and `[]]`. A `\` in the mask moves files into (new) subdirectories.
- **Search & Replace** after the mask: several texts separated by `|`, `*` and `?` wildcards,
  case sensitive (`^`), first occurrence only (`1x`), in the extension (`[E]`), regular expressions
  with `$1` groups and substitution of the whole name. Global case conversion including English
  title case.
- The list can be reordered (drag, **Shift+Up/Down**) and items removed (**Del**); name conflicts
  are shown and can be resolved with `name (2).ext`; swaps (a->b, b->a) work.
- **Undo** the last run (also after closing the tool), result list, **next step** (**F5**) to apply
  another rule to the results, load new names from a file or edit them as text, presets.

## 0.12.0 (2026-11-25): find files
- **Alt+F7** opens **Find Files** (non-modal, results appear while searching). Search for TC
  masks (`*.cpp *.h | *.bak build\` - names after `|` are excluded, directories ending in `\` are
  not searched) or a regular expression, in one or more directories (`;`, or `@list.txt` with one
  directory per line), to any depth or a limited one.
- **Find text**: case sensitive, whole words, regular expression, hex bytes, NOT containing, in
  ANSI, UTF-8 and/or UTF-16; files of any size are read in chunks.
- **Advanced**: date range, not older than (minutes to years), size (=, <, >), attributes
  (read-only, hidden, system, archive, directory; grayed = don't care), and **duplicate files**
  with the same name, size and/or contents (shown in groups).
- **Load/Save** searches by name. Mask and text histories.
- Results: **Go to file** (double click), **View** (F3), **Feed to listbox**: the results appear
  in the panel as a list (names relative to the search directory) where files can be viewed,
  edited, copied, moved, renamed and deleted; ".." returns to the directory.
- **Alt+Shift+F7** opens another search window; a command searches the directory under the cursor.

## 0.11.0 (2026-11-25): editor, associations and context menu
- **F4** edits the marked files (or the file under the cursor) with the configured editor, or the
  system's: Notepad on Windows, the default text editor on macOS, `xdg-open` elsewhere.
  **Shift+F4** asks for a name, creates the file if needed (also in new subdirectories), puts the
  cursor on it and edits it.
- **Internal associations** (Files > Internal Associations): commands per file type (TC masks)
  for Enter, F3 and F4 that take precedence over the system associations, the Lister and the
  editor. `%1` is the file, `%N` its name, `%P` its directory. Alt+F3 still opens the Lister.
- **Open With** (Files menu): the system dialog on Windows, a program chooser elsewhere.
- **Context menu** (right click, **Shift+F10**): open, open with, internal association, view,
  edit, cut/copy/paste, copy names, rename, delete and a "New" submenu (folder, text file).

## 0.10.0 (2026-11-25): Lister and quick view
- **F3** opens the **Lister** for the marked files (or the file under the cursor), **Shift+F3** for
  the file under the cursor only; **N** / **P** step through several files.
- Modes (keys **1**-**7**): text, binary (fixed width), hex, image, HTML, Unicode (UTF-16) and
  UTF-8, chosen automatically from the contents. Text encodings: ANSI (**A**), DOS (**S**),
  UTF-8, UTF-16 with byte order mark detection. Hex and binary modes show files of any size
  (memory-mapped); text modes show the first 16 MB.
- Find (**F7** / **Ctrl+F**, **F3** / **Shift+F3** next and previous): text with or without case;
  in hex and binary modes text or hex bytes (`4D 5A`). Copy and select all.
- Word wrap (**W**), variable width font (**V**), zoom (**+** / **-**, **Ctrl+wheel**, **Ctrl+0**),
  images fitted to the window (**F**) or zoomed (Qt's image formats). **F2** reloads, **F11**
  maximizes, **Alt+Enter** full screen, **Esc** / **Q** / **F10** close.
- **Ctrl+Q** shows the **quick view** in the other panel: it follows the cursor (directories show
  their number of files and size). **Ctrl+Shift+Q** opens a separate quick view window.
- An external viewer can be configured (Configuration > Options > Viewer); **Alt+F3** then opens
  the Lister, and the other way around.

## 0.9.0 (2026-11-24): clipboard and drag and drop
- **Ctrl+C** / **Ctrl+X** put the marked files (or the one under the cursor) on the clipboard,
  **Ctrl+V** copies or moves them into the current directory. The clipboard is shared with
  Explorer, Finder, Nautilus and Dolphin in both directions (including "cut"). Pasting copies into
  their own directory creates `name (2).ext`; cut files are pasted once.
- **Drag and drop**: drag marked files (or the file under the mouse) to the other panel, onto a
  directory or ".." in a list, onto a folder tab, or to other applications; files dragged from other
  applications can be dropped too. Dropping copies, **Shift** moves. Drops into the files' own
  directory or into themselves are refused. Directories dropped on the free space of the tab header
  open as new tabs.
- Drops show the copy/move dialog first (target and rename mask can be changed), which can be
  turned off in Configuration > Options > Copy/Delete.

## 0.8.0 (2026-11-24): navigation
- **History**: **Alt+Left** / **Alt+Right** go back and forward through the visited directories
  (per tab), **Alt+Down** or the ▾ button next to the path list them (each directory once; an
  unfiltered list is available as a command).
- **Directory hotlist** (**Ctrl+D** or the * button): bookmarked directories in nested submenus
  with separators; **Shift** opens the chosen directory in a new tab. "Add current directory" and
  an editor (add, submenus, separators, rename in place, drag or move entries). Stored in Total
  Commander's `[DirMenu]` format.
- **Breadcrumbs**: every part of the path above the list is clickable; a click beside the parts
  (or `cm_EditPath`, **Alt+F11** / **Alt+F12** for the left/right panel) edits the path with
  directory auto-completion. A typed file name opens its directory with the file selected.
- **Directory tree** (**Alt+F10**): pick a directory from the tree of the current drive.
- **Ctrl+U** swaps the directories of both panels, "Target = Source" copies the source directory
  to the target panel, **Ctrl+Left** / **Ctrl+Right** show the directory under the cursor in the
  left / right panel.
- **Synchronous directory changing**: entering a subdirectory (or going up) in the source panel
  does the same in the target panel when it has a subdirectory with that name.
- **Drive buttons** above each panel (default on Windows), next/previous drive commands,
  `cm_GoToDriveC`... The last directory of each drive is remembered across sessions (or always go
  to the root, an option). The drive menu also lists Home, Desktop, Documents and Downloads;
  commands for the desktop, the drive list and the trash / recycle bin.

## 0.7.0 (2026-11-24): folder tabs
- **Folder tabs** above each panel. Every tab keeps its own directory, cursor, marked files,
  view (Brief/Full), sort order and file filter. The tab header appears as soon as there are two
  tabs (optionally always).
- **Ctrl+T** opens a new tab with the current directory, **Ctrl+Shift+T** in the background;
  **Ctrl+Up** opens the directory under the cursor in a new tab (in the background unless
  configured), **Ctrl+Shift+Up** in the other panel. Double or middle click on the free tab header
  space opens a tab too.
- **Ctrl+Tab** / **Ctrl+Shift+Tab** switch tabs, **Ctrl+Shift+A** lists all tabs as a menu;
  internal commands activate tab N (`cm_SrcActivateTab1`..., also for the left/right panel).
- **Ctrl+W** closes the tab (also middle click, optionally double click), **Ctrl+Shift+W** closes
  all but the current and the locked tabs; close duplicates; recently closed tabs can be reopened.
- Tabs can be dragged, moved left/right, renamed, duplicated and copied to the other panel
  (right click on a tab). **Ctrl+Shift+U** swaps the panels together with their tabs.
- **Locked tabs** (`*` in front): changing the directory opens a new tab instead. "Locked, but
  directory changes allowed": the tab returns to its directory when activated, when its title
  is clicked again, or with the root command (`!` shows it has left its directory).
- Tabs are saved with the window. Save the tabs of one or both panels to a `.tab` file and load
  them again, replacing or adding to the open tabs (tab context menu or Commands > Folder Tabs).
- Configuration > Options > Folder Tabs: header with one tab, double click closes, Ctrl+Up in
  the foreground, new tabs next to the current one, lock marker, return to the locked directory,
  title length limit.

## 0.6.0 (2026-11-24): command line and quick search
- **Command line**: letters typed in a file list go to the command line; **Enter** runs it in
  the active panel's directory (programs, documents, shell commands such as `dir` or `ls`),
  **Shift+Enter** runs it in a console/terminal window that stays open. Enter on an empty
  command line opens the entry under the cursor.
- Built-in commands: `cd` (also `cd..`, `cd \`, `cd d:`, `cd ~`), `md` (several levels at
  once), `rd`, and any internal command name (`cm_SrcShort`, ...). Variables: `%NAME%`
  (environment, plus `%COMMANDER_PATH%`, `%COMMANDER_EXE%`, `%COMMANDER_INI%`), and `$NAME` for
  cd/md/rd on macOS/Linux.
- **Ctrl+Enter** / **Ctrl+Shift+Enter** append the name / full path under the cursor (quoted if it
  has spaces), **Ctrl+P** appends the current path. **Alt+F8** or **Ctrl+Down** open the history,
  **Ctrl+E** recalls the previous command. Editing keys: **Ctrl+Y** clear, **Ctrl+K** delete to
  the end, **Ctrl+W** / **Ctrl+T** delete the word left / right, **Esc** clears and returns to
  the list, **Tab** returns, **Up/Down/PgUp/PgDn** move the list cursor. The history is saved.
- **Open terminal** (Commands menu): a command prompt on Windows, Terminal on macOS, the
  configured terminal emulator on Linux.
- **Quick search** with **Ctrl+Alt+letters** (AltGr+letters): a search box below the list moves
  the cursor to the first name starting with the typed text; **Up/Down** jump between matches,
  a `*` first searches anywhere in the name, text that matches nothing is refused, **Enter**
  opens, **Esc** closes. Configurable: Alt+letters, letters only, or disabled; exact match at the
  beginning and before a typed dot (Configuration > Options > Quick Search).
- **Quick filter** (**Ctrl+S**, or the Filter button / Ctrl+S in the search box): only matching
  entries stay visible, shown in the status line; it stays after closing the box and is removed
  with **Esc**, F2/Ctrl+R or by changing the directory. **Ctrl+Shift+S** brings back the last filter.
- **F10** activates the main menu.

## 0.5.0 (2026-11-24): settings and appearance
- **Options dialog** (Configuration > Options; Preferences / Cmd+, on macOS) with the pages
  Layout, Display, Colors, Font, Operation and Copy/Delete. Apply and OK take effect at once;
  everything is stored in the INI settings file.
- **Layout**: show or hide the current directory, drive button, column header, status line,
  command line and function key buttons (also from Configuration > Screen Layout); panels above
  each other (vertical arrangement); window separator at 50% or 100% (only the active panel).
- **Dark mode**: follow the system, always light or always dark (Configuration > Dark Mode
  toggles it).
- **Display**: hidden and system files, square brackets around directory names (`[dir]`),
  natural or alphabetical sorting, directories always sorted by name.
- **Colors**: the color of marked files, and **colors by file type**: TC masks such as
  `*.zip *.7z *.rar` (or `*\` for directories) with a color each; the first matching rule wins
  and the rules can be switched off. **Font** of the file lists.
- **Operation**: Num+/Num* also select folders, automatic refresh, rename selects only the name,
  and Total Commander's classic **right-button marking** (right click toggles a mark, dragging
  with the right button marks or unmarks a run of entries).
- **Copy/Delete**: F8/Del to the trash or not; confirmations for deleting, deleting non-empty
  directories, overwriting files, and overwriting/deleting read-only files can be turned off.
- Save the window position or all settings now, or open the settings file in the editor.

## 0.4.0 (2026-11-24): file operations
- **Copy (F5)** and **move/rename (F6)** the marked entries (or the one under the cursor) to the
  other panel. The dialog proposes `<target>\*.*` and accepts, like Total Commander:
  - a directory (created if needed), or a directory plus a rename mask such as `*.bak`,
    `h?.txt`, `F*Rest.*` or `start_**_rest.*` (applied to all copied files);
  - a new name for a single entry, also relative (`copy.txt` copies within the directory);
  - "Only files of this type" (`*.txt | *.tmp`) to copy or move part of a tree.
- **Shift+F5** copies within the same directory, **Shift+F6** renames in place (an editor over
  the name with the part before the extension selected).
- **F7** creates a directory (also several levels, `a\b\c`); **Shift+F7** creates it in the
  other panel, proposing the name under the cursor.
- **F8 / Del** move to the trash (recycle bin), **Shift+F8 / Shift+Del** delete permanently,
  after a confirmation; non-empty directories and read-only files are confirmed again (Yes / All /
  Skip / Cancel). Deleting a symbolic link or junction never touches what it points to.
- When a file exists: Overwrite, Overwrite All, Skip, Skip All, Overwrite All Older, Rename, and
  under "More Options" auto-rename copied files (`name (2).ext`), auto-rename the existing files,
  overwrite older and equally old files, copy only larger or only smaller files. Errors offer
  Retry, Skip, Skip All and Cancel.
- Operations run in the background with a progress window (current file, total, pause, cancel);
  you can keep browsing meanwhile. Moves within one drive are instant renames; files keep their
  timestamps and attributes (Windows `CopyFileEx`, macOS `copyfile` with APFS cloning).
- Processed entries are unmarked; Num / restores the selection from before the operation. Both
  panels refresh afterwards.

## 0.3.0 (2026-11-24): marking (selecting) files
- Total Commander style marking, separate from the cursor: marked entries are shown in red
  (a lighter red in dark mode). File commands act on the marked entries, or on the entry under
  the cursor when nothing is marked.
- **Keyboard**: Insert marks/unmarks and moves down; Space does the same and also measures an
  unmarked directory (its size replaces `<DIR>`); Shift+Up/Down marks while moving.
- **Mouse**: Ctrl+click marks/unmarks one entry, Shift+click marks a range; a plain click only
  moves the cursor.
- **Groups** (numeric keypad): Num+ select group and Num- unselect group by mask (e.g.
  `*.txt *.doc | old*`), Num* invert, Ctrl+A / Ctrl+Num+ select all, Ctrl+Num- unselect all,
  Alt+Num+/- same extension, Num/ restore selection; Shift variants include or exclude folders
  like in TC. All TC variants exist as commands (`cm_SelectFiles`, `cm_ExchangeSelBoth`, ...).
- **Mark menu**: save/restore selection, save the selection to a file (UTF-8, ANSI or Unicode),
  load it from a file or the clipboard, copy names / full paths / UNC paths / all columns (with or
  without headers) to the clipboard, calculate the size of all directories.
- **Directory sizes**: Alt+Shift+Enter measures all subdirectories in the background; Esc aborts.
- Show > Only Selected Files hides unmarked entries. The status line shows marked and total
  sizes and counts.

## 0.2.2 (2026-11-24): build fixes
- The CMake configuration is refreshed automatically when the version changes, so the macOS
  application bundle always reports the current version (it kept the version of the first build).
- `tools/remote_test.sh` keeps the remote clone's `origin/main` in step after verifying `main`.

## 0.2.1 (2026-11-24): macOS fixes
- Verified on macOS (Apple Silicon, Qt 6.12.1): builds without warnings, all tests pass, and
  `./install.sh` produces a self-contained `OrthrusFM.app`.
- Dot files are reliably treated as hidden on macOS and Linux.
- `./test.sh` and `./install.sh` set up the Qt environment themselves (they failed when CMake was
  not already on the PATH).
- `build.sh` / `build.bat` start a fresh configuration automatically when the Qt the build tree was
  made with has been removed or replaced by a newer version (previously the build failed after a
  Qt update until `build/` was deleted by hand).
- `tools/remote_test.sh user@host` builds and tests the current branch on another Mac or Linux
  machine over SSH.

## 0.2.0 (2026-11-24): views, sorting and filtering
- **Brief view** (Ctrl+F1): names only, flowing in columns; **Full view** (Ctrl+F2): all details.
  Switching keeps the cursor on the same entry.
- **Sorting**: Ctrl+F3 name, Ctrl+F4 extension, Ctrl+F5 date (newest first), Ctrl+F6 size
  (largest first), Ctrl+F7 unsorted (file system order). Choosing the same order again, or
  clicking the same column header, reverses it; "Reversed Order" in the Show menu does the same.
  The column header shows the sort direction. Directories stay above files; with
  `cm_SwitchDirSort` they are always sorted by name.
- **File type filters**: Ctrl+F10 all files, Ctrl+F11 programs only, Ctrl+F12 a custom mask in
  Total Commander syntax (`*.cpp *.h | moc_*`, `"name with spaces.txt"`, `build\` for
  directories), with a history of recent masks; the Show menu re-applies the last mask. An
  active filter is shown in the status line.
- **Hidden and system files** are hidden by default, like in TC; Show > Show Hidden Files
  (and Show System Files on Windows) toggles them for both panels.
- **Auto-refresh**: a panel re-reads its directory shortly after files are added, removed or
  changed, keeping the cursor in place (`cm_SwitchWatchDirs` turns this off).
- The Show menu follows Total Commander's layout and its check marks show the active panel's
  state. Every view/sort/filter command also exists for the left and right panel explicitly
  (`cm_LeftShort`, `cm_RightByExt`, `cm_LeftSortByCol4`, ...) for future button bars and hotkeys.
- View mode, sort order and filter of each panel, and the display options, are remembered.

## 0.1.0 (2026-11-24): browsing local disks
- Both panels list real directories in Total Commander's "Full" view: Name, Ext, Size, Date
  and Attr columns, system file icons, a `..` entry at the top, directories before files,
  names sorted case-insensitively. Directories are read in the background, so a slow drive
  never freezes the window. Attributes show as `rahs` letters on Windows and as permissions
  (`rwxr-xr-x`) on macOS/Linux.
- Navigation: **Enter** or double-click opens a directory, starts a program or opens a file
  with its associated application; **Backspace** / **Ctrl+PgUp** go to the parent directory
  (the cursor lands on the directory you came from); **Ctrl+\\** (or Ctrl+<) goes to the root;
  **Ctrl+PgDn** opens the directory under the cursor (on macOS also application bundles);
  **Ctrl+R** / **F2** re-read the directory, keeping the cursor on the same entry. If the shown
  directory was deleted, the panel moves up to the nearest existing directory.
- **Tab** switches between the panels; the active (source) panel has a highlighted header.
- Drive / volume menu per panel: **Alt+F1** (left), **Alt+F2** (right) or the drive button in the
  panel header. It lists drives (Windows) or mounted volumes and the home folder (macOS/Linux)
  with labels and free space, and returns to the last directory visited on that volume.
- Each panel header shows the current drive, the path and the free space; the status line shows
  the number of files and directories and their total size.
- **Shift+Esc** minimizes the window. Both panel directories and the active side are remembered
  between sessions.
- Every action is an internal command with Total Commander's name (`cm_GoToParent`,
  `cm_RereadSource`, ...); menus, keys and the function key bar all run these commands.

## 0.0.1 (2026-11-24): project foundation
- Main window laid out like Total Commander: two file panels in a resizable splitter, a command
  line and the function key bar (F3 View ... Alt+F4 Exit). The panel with keyboard focus is the
  active (source) panel and is highlighted. File lists are still empty; browsing arrives in 0.1.0.
- Window size, position and splitter position are remembered between sessions (INI settings file).
- Menus: Files > Quit, Help > About Orthrus-FM / About Qt.
- Command line options: `--help`, `--version`, and the developer aids `--grab-window <file.png>`
  (renders the main window invisibly into a PNG and exits) and `--grab-commands cm_A,cm_B`
  (internal commands to run before grabbing).
- Builds with CMake on Windows (Qt llvm-mingw), macOS and Linux, and with the Visual Studio 2026
  solution (MSVC and clang-cl); unit tests with Qt Test; API docs with Doxygen.
