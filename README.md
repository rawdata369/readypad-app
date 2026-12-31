# ReadyPad

***Open first. Save anytime.*** A notepad for the Mac, by [RawData Studio](https://rawdatastudio.com).

ReadyPad opens on a page you can type into the moment you launch it. No folder to pick, no file to name, no dialog in the way. Every tab you leave open, saved or not, is still there the next time you open it, even after a restart. When you want a real file, save it, wherever and whenever you like.

**Version 1.0.2** · [Download it at readypad.app](https://readypad.app/#get) · for Macs with Apple Silicon, macOS 15 and later

> This repository is ReadyPad's public home: progress, screenshots as they come, and a place for your questions and ideas. The app's source code is private while we build it.

## The Idea
Windows has Notepad: launch it and a page is waiting, and your unsaved tabs are still there tomorrow. On the Mac, most editors ask where to save before you've written a word. ReadyPad brings that open-first way of working to the Mac.

- **A page the moment it opens**: launch and type. Nothing to set up first
- **Nothing lost**: every tab, saved to a file or not, comes back after you quit, restart or update, and if the app ever stops unexpectedly
- **Save when you're ready**: a file on disk is your choice, never a toll to start writing, and ReadyPad never nags about unsaved tabs
- **Your files, exactly as they were**: open a file and save it, and it stays byte-for-byte the same, its text encoding and line endings included, whether it came from a Mac, Windows or Linux
- **A full editor's structure, made for the Mac**: tabs, find and replace, encodings shown plainly, in a native Mac window that feels at home
- **Private by design**: everything stays on your Mac. No accounts, no analytics, no telemetry. ReadyPad reaches the network for two things only: checking a licence key, and reading the newest version's number from readypad.app at most once a day, which you can turn off

## What's Built So Far
- **The plan**: the name, what ReadyPad must always do, and the tools to test every change in the app itself, including files in every text encoding and line ending
- **The design**:
  - Closing a tab never asks you anything. Closed something by mistake? Reopen it, for up to 30 days
  - ReadyPad has its own tab strip in the title bar, with a dot on tabs that have unsaved changes
  - Short, familiar menus to start. More tools (line numbers, text tools, find in files and more) are there when you turn them on
- **Where to get it**: a direct download from [readypad.app](https://readypad.app), signed and notarized by Apple, for Macs with Apple Silicon on macOS 15 and later. Free to download, the notepad free for ever, every tool free for 14 days, then one payment keeps them on. The Mac App Store copy comes later
- **The first build**: ReadyPad launches straight onto a blank page, ready for typing, with no dialog first. What you type stays exactly as typed (no curly quotes, autocorrect or surprise full stops after two spaces sneaking in), and quitting never asks a question
- **Tabs**: open as many as you like, each with its own text and undo, in ReadyPad's own tab bar in the title bar. A dot marks unsaved changes; drag tabs into order; ⌃Tab and ⌘1 to ⌘9 move between them. Closing a tab never asks, and ⇧⌘T brings it back with its text
- **Opening and saving files**: open files with ⌘O, from Finder's Open With, or by dropping them on ReadyPad in the Dock, each in its own tab named after the file. ⌘S saves straight away, without a question once a tab has a file; Save As makes a copy elsewhere. A file keeps its text encoding, line endings, Finder tags and creation date, and a file you didn't change isn't rewritten. If a file is read-only, can't hold a character you typed, or was changed by another app since you opened it, ReadyPad tells you plainly and your text stays in its tab. Large files open in the background, so you can type straight away
- **Menus, the status bar and the look**: short, familiar menus; a status bar showing the line and column and the file's encoding and line endings in plain words; find and replace with the Mac's own find bar; Word Wrap and the text size, remembered for next time; File › Recently Closed for the last ten tabs you closed; a monospaced font in light and dark, and a tab bar that fades softly where more tabs wait. Settings, where you choose System, Light or Dark for ReadyPad, and turn on the optional tools

- **Encodings and line endings**: click the encoding in the status bar to reopen a file ReadyPad read the wrong way, say a Japanese file taken for Western, or to convert it to another of 16 encodings, grouped by language. Click the line endings to switch between Unix, Windows and classic Mac, or to make a file that mixes them consistent. The Save panel offers both. A character the new encoding can't hold is named, with its line, before anything changes, and the tab shows a dot until you save. Prefer the menu bar? Turn on the Encoding menu in Settings › Features for the same choices there
- **Your tabs come back**: quit ReadyPad, restart the Mac, or have it crash, and every tab returns with its text, saved or not, in its order, each with its cursor and the place you had scrolled to. Quitting never asks. A file you hadn't changed is read fresh, so it shows what's on disk now. Closed tabs stay in Recently Closed across restarts
- **Files that moved or went away**: move or rename a file while ReadyPad is closed and its tab follows it. If a file was deleted, put in the Trash or is on a disk that isn't connected, its tab stays, says so plainly, and keeps any text you had typed; saving asks where. A tab with nothing left to show offers Locate… to choose the file again. Connect the disk and its tabs fill in on their own
- **Very long lines**: a file with an enormously long line, such as minified JSON or a one-line log, opens at once and stays quick: turning Word Wrap on or off no longer freezes the window, and typing in it is immediate. Such a line is shown in rows of about 2,000 characters, broken after a space or a comma where it can be; the file itself is never changed. Very large files jump to their end and take typing at once
- **Open Recent**: File › Open Recent lists the files you opened or saved lately, newest first, and follows a file you moved
- **Files changed by another app**: if another app changes a file you have open, ReadyPad shows the new text right away; if you have unsaved changes, a bar over the page asks: Reload (which you can undo), Keep Mine or Keep Both. This works for files on another computer's shared folder too. A file renamed while open is followed; one deleted keeps its tab and your text
- **Line numbers**: the first tool you turn on in Settings › Features. Each line is numbered beside the page (a long line that wraps gets one number), the line you're on is gently highlighted, and Edit › Go to Line (⌘L), or a click on the line and column in the status bar, jumps to any line, even in a file of hundreds of thousands of lines
- **The Format menu and format bar**: choose the font, text size and line spacing of your pages; change case (UPPERCASE, lowercase, Title Case, Sentence case); and type Markdown marks for bold, italic, headings, lists and links with a shortcut. Your files stay plain text. View › Show Format Bar puts the same tools in a row under the tabs; it is hidden until you ask for it. Free for ever
- **Word of a new version**: when one is out, a bar over the page says so, never a pop-up at launch. Turn it off in Settings › General, or look at once with ReadyPad › Check for Updates…
- **Text tools**: turn them on in Settings › Features and a Text menu appears to sort lines (A to Z, Z to A, ignoring case, or by number, so file9 comes before file10), reverse them, remove duplicate or blank lines and trim stray spaces. Each works on your selection or the whole page, one ⌘Z undoes it, and your file's line endings are kept. Even a 50 MB file is sorted in a fraction of a second
- **Syntax colouring**: turn it on in Settings › Features and code shows in colour, in almost 200 languages, found from the file's name or its first line, in colours close to Xcode's for light and dark mode. ReadyPad asks first, in a bar over the page: "This looks like Python." Show it in Python, keep it plain, or tick "Always for .py files" so it stops asking; change your mind any time from the language menu or Settings. With colouring off, the same bar offers it on each code file you open, until you choose Don't Offer Again. The language shows at the end of the status bar, where a click changes it, and each tab remembers its choice. The colours are drawn over your text and never saved into it, and even a 4 MB file colours without making you wait
- **Search**: turn it on in Settings › Features for a Search menu and a Find window. Find plain text or a regular expression, match case or whole words only, in the tab in front, in every open tab at once, or in every file of a folder you choose, with a filter such as `*.md`, hidden files such as `.env` included if you tick them. Files that aren't text, or are very large, are passed over and counted. Find All lists every match in a pane under the page, tab by tab with its line, and a click takes you straight there; F4 steps through them. Replace one match or all of them, with a regular expression's groups if you like, in one step that ⌘Z takes back, and nothing is saved until you choose: replacing in a folder asks first, then opens each changed file in its own tab, unsaved. Even a 50 MB file is searched in under two seconds while you keep typing
- **Named sessions**: turn them on in Settings › Features to keep groups of tabs under a name, say Work and Home, and switch between them from File › Sessions or the session's name at the bottom left of the window. A session comes back exactly as you left it: its tabs in order, unsaved text, files in their own encodings, and the cursor where it was. Sessions are kept as you go, like every tab in ReadyPad, so there is nothing to save. Deleting a session asks first, and its unsaved tabs wait in File › Recently Closed for 30 days
- **Column editing**: turn it on in Settings › Features, then Option-drag (or Option-Shift with the arrow keys) to select a box, the same columns on every line. Type, delete or paste and every line of the box changes at once; a line shorter than the box takes the text at its end, no spaces added, and one ⌘Z takes back each key. Copy a box and paste it back as a box anywhere. Edit › Column Editor… puts a text or a run of numbers down a column: a first number, a step, a repeat, zeros or spaces in front, in decimal, hexadecimal, octal or binary. Tabs line up four characters wide, and one key into 100,000 lines of a 50 MB file takes about a twentieth of a second
- **Split view**: turn it on in Settings › Features, then View › Split (⌃⌘S) shows a page in two panes, one over the other, or side by side with one more click. Each pane scrolls on its own with its own cursor, so you can read one part of a file while you edit another; what you type in either shows in both at once, and ⌘Z undoes it from either. Drag the divider to the edge to close a pane. A split tab comes back as you left it after a quit or a restart, and even a 50 MB file splits, scrolls and resizes without a pause
- **Document map**: turn it on in Settings › Features and the whole page appears in miniature at the window's right edge, in its colours, with the part you are looking at marked. Click a line there to jump to it, drag the marked part to move through the page, or scroll over it; with a split page it follows the pane you are typing in. View › Document Map hides it. It is as quick on a 50 MB file as on a short note

## Screenshots
**Exactly as typed**: text lined up with spaces stays lined up, with no surprise full stops after two spaces.

![A packing list lined up with spaces in ReadyPad](media/exactly-as-typed.png)

**Settings › Features**: ReadyPad starts simple; turn on the tools you want.

![The Features window with line numbers, text tools, syntax colouring and the Encoding menu](media/settings-features.png)

**The Encoding menu**: reopen a file read the wrong way in any of 16 encodings, grouped by language.

![Encoding › Reopen with Encoding, listing encodings by language](media/encoding-reopen.png)

**Find in files**: search every file of a folder, with a filter if you like. Files that aren't text, or are very large, are passed over and counted.

![The Find window looking in a folder, and 7 matches in 4 files listed in the pane under the page](media/find-in-files.png)

**A result opens its file**: a double click opens the file with the match selected, in whatever encoding it was saved.

![A Windows-1252 file opened from a search result, its match selected](media/result-opens-file.png)

**Replace in files, never saved**: replacing in a folder asks first, then opens each changed file in its own tab, unsaved, until you choose to save.

![Four tabs with unsaved changes after Replace All in a folder](media/replace-in-files.png)

**Named sessions**: the session you're in shows at the bottom left; a click lists every session with its tabs, ready to switch.

![The sessions menu above the status bar, listing Main with 1 tab and Work with 3 tabs](media/sessions-menu.png)

**Back as you left it**: open a session again and its tabs return with their unsaved changes, each file in its own encoding.

![Three tabs back in the Work session, a Windows-1252 file shown in its encoding with Windows line endings](media/session-back-as-left.png)

**Nothing lost on delete**: deleting a session asks first, and its unsaved tabs wait in Recently Closed for 30 days.

![The question before deleting the session Main, saying its unsaved tabs go to Recently Closed for 30 days](media/delete-session.png)

**Column editing**: an Option-drag selects a box, the same columns on every line; shorter lines show a cursor at their end.

![A box selected over the equals signs of eight lines, a cursor at the end of a short line and an empty one](media/column-box.png)

**Typed once, into every line**: what you type goes into every line of the box at once; a short line takes it at its end.

![":=" typed into all eight lines of the box at once](media/typed-into-every-line.png)

**The Column Editor**: put a text, or a run of numbers with a step, a repeat and zeros in front, down a column.

![The Column Editor with Numbers chosen, starting at 8 with leading zeros](media/column-editor.png)

**Numbers in any base**: ten lines numbered in decimal, then again in hexadecimal.

![Ten lines reading item0809, item090A through item1712](media/column-numbers-hex.png)

**100,000 lines at once**: one key into 100,000 lines of a 50 MB log, in about a twentieth of a second.

![A 50 MB log with "#ab" typed at the start of its first 100,000 lines](media/100k-lines-at-once.png)

**Split view**: one file in two panes, each scrolled to its own place with its own cursor; type in either and both show it.

![A Python file split in two panes, the top at its first function and the bottom at its 36th, line numbers in each](media/split-two-places.png)

**Side by side**: turn the split sideways, each pane keeping the line it was on, coloured in both.

![The same Python file in two panes side by side, scrolled to different places](media/side-by-side.png)

**Both ends of a 50 MB file**: its first line above, its last below, a word typed at the very end, nothing waiting.

![A 50 MB log split: line 1 in the top pane, the last lines and the word "end" in the bottom pane](media/50mb-both-ends.png)

**The format bar**: font, size, spacing, case and Markdown marks in a row under the tabs, when you want it there.

![The format bar under the tabs, over a trip list written with Markdown marks](media/format-bar.png)

**Document map**: the whole page in miniature at the window's edge, in its colours, the part you are looking at marked; click or drag there to move through it.

![A 1,600-line Python file with its document map at the right edge, the lines in view shaded](media/map-python.png)

**The map with a split page**: it follows the pane you are typing in, here the lower one at the end of the file.

![A Python file split in two panes, the map's shaded box at its foot beside the lower pane](media/map-split.png)

**In the dark**: the map follows the app's appearance.

![The Python file and its document map in the dark appearance](media/map-dark.png)

**A 50 MB log**: the marked part dragged to the middle, line 376,550 of 641,027, nothing waiting.

![A 50 MB log at line 376,550 with its document map, the shaded box part way down](media/map-50mb.png)

## Roadmap
| Phase | Status |
| --- | --- |
| Foundations | Done · December 2026: the name, the plan and the design, a native Mac app in Swift with a Rust core |
| The Editor: a window of tabs, typing, files opened and saved exactly as they were | Done · December 2026: opens on a page, with tabs; files opened and saved exactly; menus, find and the status bar; any encoding and line ending |
| Nothing Lost: every tab kept and restored, saved or not | Done · December 2026: tabs kept and restored after a quit, restart or crash; files moved, deleted or on a disconnected disk handled without losing a tab |
| More When You Want It: the first optional tools, recent files, very large files | In progress · very long lines and very large files without freezing; recent files; noticing a file changed by another app; line numbers, the current line and Go to Line; text tools; syntax colouring for almost 200 languages, offered in a bar, never a dialog; an Encoding menu; search with regular expressions across all open tabs and in the files of a folder; named sessions, groups of tabs you switch between; column editing and a Column Editor for text and numbers; split view, one page in two panes; a document map, the page in miniature beside it. Every optional tool planned is built |
| Polish and Release | Version 1.0.2 released · December 2026: the Format menu and format bar, and word of new versions; appearance, System, Light or Dark; the app icon; a 14-day trial, then one payment; signed and notarized by Apple; licence notices in ReadyPad › Acknowledgements. Next: more polish, and the Mac App Store |

## Get Involved
- **Questions, ideas, or just want to say hi?** Start a thread in [Discussions](../../discussions).
- **Something you'd want from a Mac notepad?** Open an [issue](../../issues/new/choose).
- **Follow along** at [rawdatastudio.com](https://rawdatastudio.com).
