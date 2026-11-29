# mdevc Help

mdevc is a Visual Studio Code extension that lets you edit Markdown files directly, in a view that looks just like the
preview. There is no separate editing pane and preview pane, so you can keep writing while you see exactly how the
formatting looks.

You can open this help at any time by right-clicking in the editor and choosing "Open Help"
(or by running "mdevc: Open Help" from the Command Palette). It opens read-only.

## Contents

- [Opening files](#opening-files)
- [The screen](#the-screen)
- [Basic operations](#basic-operations)
- [Formatting](#formatting)
- [Tables](#tables)
- [Excel and other apps](#excel-and-other-apps)
- [Images](#images)
- [Links](#links)
- [Outline](#outline)
- [Find and replace](#find-and-replace)
- [Source mode](#source-mode)
- [Settings](#settings)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Troubleshooting](#troubleshooting)

## Opening files

When you open a `.md` or `.markdown` file from the Explorer or elsewhere, it opens in the mdevc editor.

To edit the file as plain text, click the "Reopen with Text Editor" button at the top right of the editor
(or run "mdevc: Reopen with Text Editor" from the Command Palette).
To go back to mdevc from the text editor, click the "Reopen with mdevc" button at the top right (or right-click the file
in the Explorer → "Reopen with mdevc", or run "mdevc: Reopen with mdevc" from the Command Palette).

## The screen

- **Editing area**: where you write. What you see here is exactly what is saved.
- **Status bar** (bottom): the "Show Source" button at the left switches between source mode and the
  normal view (in source mode, it reads "Show Markdown"). When there are unsaved changes,
  "● Unsaved" is shown; when you hover over a link, its target is shown.
- **mdevc Outline** (in the Explorer side bar of VS Code): the list of headings in the current file
  (see [Outline](#outline)).

You can change the zoom of the document with **Ctrl++**, **Ctrl+-**, **Ctrl+0** (back to 100%), or **Ctrl+mouse wheel**
(over the editing area). Text and images are zoomed together. The status bar and other parts keep their size.

The light or dark appearance follows the VS Code color theme
(File > Preferences > Theme) automatically.

## Basic operations

| Operation | How |
|---|---|
| Save | `Ctrl+S` (VS Code File > Save) |
| Save as | `Ctrl+Shift+S` (VS Code File > Save As...) |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` (`Ctrl+Shift+Z` also redoes) |
| Cut / copy / paste | `Ctrl+X` / `Ctrl+C` / `Ctrl+V` (also from the right-click menu) |
| Select all | `Ctrl+A` (right-click → "Select All") |
| Close | `Ctrl+W` (closes the VS Code tab) |

The right-click menu can also be used with the keyboard (Up / Down to choose an item, Enter to run it, Right to open a
submenu and Left to close it, Esc to close the menu).

When there are unsaved changes, a "●" appears next to the tab name. Confirmation when closing,
and reloading when another app changes the file, work just as they do for text files in VS Code.

### Parts you did not edit are saved as they were

mdevc rewrites only the blocks (headings, paragraphs, lists, tables, code blocks, and so on) that you actually edited.
Everything you did not touch keeps the way it was written when the file was loaded (spacing, line break positions, etc.).
So opening and saving a file does not fill your diff with unrelated changes.

## Formatting

Formatting is shown as it will look, right in the editing area.

| What you want | How to type it |
|---|---|
| Heading | `#` followed by a space at the start of a line (`#` to `######` for headings 1 to 6) |
| Quote | `>` followed by a space at the start of a line |
| Bold | `**text to make bold**`, or select text and press `Ctrl+B` |
| Italic | `*text to make italic*`, or select text and press `Ctrl+I` |
| Strikethrough | `~~text to strike through~~`, or select text and press `Alt+Shift+5` |
| Underline | Select text and press `Ctrl+U` (saved as `<u>…</u>`) |
| Highlight | `==text to highlight==` |
| Inline code | `` `text to make code` ``, or select text and press `` Ctrl+Shift+` `` (on a Japanese keyboard, the key at the position of `Ctrl+Shift+@`) |
| Bulleted list | `-` (or `*`, `+`) followed by a space at the start of a line |
| Numbered list | A number and a period, such as `1.`, followed by a space at the start of a line (a closing parenthesis such as `1)` also works; starting with a number other than 1, such as `3.`, starts the list at that number) |
| Check box | `[ ]` (unchecked) or `[x]` (checked) followed by a space, at the start of a list item or at the start of a table cell (except in the header row; in a table cell, the space can be omitted) |
| Horizontal rule | Type `---` (or `***`, `___`) and press Enter |
| Code block | Type `` ``` `` (or `~~~`) at the start of a line (optionally followed by a language name: `` ```csharp ``) and press Enter |
| Table | Type something like `|Header 1|Header 2|` and press Enter |
| Link | `[text to show](URL)`, or `<https://...>` |
| Email link | `<name@example.com>` |

These marks are turned into formatting as soon as you type the closing mark. When the file is saved,
they are written back as the original Markdown syntax.

Select text and right-click to turn bold, italic, underline, strikethrough, inline code, and highlight on or off
from the menu (formats that are already applied have a ✓).

Select text and right-click → "Make Link…" to enter a URL and turn the selected text into a link.

Right-click → "Back to Top" shows the start of the document (and moves the cursor there).
It also works in source mode.

On a paragraph or heading, right-click → "Heading" to change the heading level (1 to 6)
or turn it back into body text (the current level has a ✓).

### Lists

- **Enter** in the middle of an item: adds the next item
- **Shift+Enter** in the middle of an item: inserts a line break inside the item (no new item)
- **Tab**: indents the item (makes it a nested list)
- **Shift+Tab**: outdents the item
- **Enter** on an empty item: leaves the list (in a nested item, moves it up one level)
  - If you move up one level in the middle of a list, the following items become nested under that item
    (this is how Markdown works). Type text in the item you moved up, and the following items line up below it.
    If you want to leave it empty, press **BackSpace** on that empty line to restore the previous shape
- **BackSpace** at the start of an item that has nested items: joins the item's text to the line above
  and moves the nested items under the previous item (as in Word)

Click a check box to check or uncheck it.
Press Enter in a check box item, and the next item also gets a check box.
Press BackSpace at the start of a check box item to remove the check box and make it a normal item.

You can also put a check box at the start of a table cell (except in the header row).
Type `[ ]` or `[x]` at the start of a cell (the space after it is optional),
and it becomes a check box (it is saved as `[ ]` or `[x]` at the start of the cell; other apps such as GitHub
show it as the text `[ ]`). Press BackSpace at the start of the cell to remove the check box.

### Headings and quotes

Press BackSpace at the start of a heading to turn it back into a normal paragraph. Press BackSpace at the start of a
quote to remove the quote. Press Enter on the last, empty line of a quote to leave the quote. Inside a quote, `# `, `- `, and `1. ` at the start of a line
also make headings and lists.

### Code blocks

Inside a code block, Enter inserts a line break. **Tab** inserts a tab character. To leave a code block,
click the line above or below it. Text pasted into a code block is inserted as is, without formatting.

Pressing BackSpace at the start of a code block that has text does not join it to the previous paragraph (so that the code
does not mix into the body text). An empty code block can be removed with BackSpace.

### Pasting

Text copied from other apps is read as Markdown and pasted as headings, lists, tables, bold, and so on.
Formatted content copied from chat apps such as Claude, from web pages, or from Word
is converted to Markdown when pasted (bulleted and numbered lists (including nested ones),
headings, bold, italic, strikethrough, links, inline code, code blocks, quotes, tables, and images.
Decorations such as text color and size are dropped). To paste without formatting,
use **Ctrl+Shift+V** (or right-click → "Paste without Formatting"). Copied images
are pasted as images (see [Images](#images)).

When you paste into a table cell, line breaks are joined into one line (a range from Excel is pasted as the cell texts
side by side). When you paste a bulleted list into a list item, the items are added after the current item.

### Line breaks within a paragraph

How a single line break in the source (one without a blank line) is shown can be chosen with the
"Soft Break" setting (see [Settings](#settings)). The default is "Do not break until a blank line":
a line break without a blank line is treated as a space, and paragraphs wrap at the width of the screen
(the same as the VS Code Markdown preview). If you switch to "Break lines as in the source",
the line breaks in the source are shown as they are. Either way, the saved content does not change.
A line that contains only an image is always shown on its own line, without being joined to the lines before and after it.

Press **Shift+Enter** in the middle of a paragraph to break the line there (it is saved as a line break in the source).

### Empty lines (several blank lines in a row)

Where three or more blank lines separate blocks, the editor shows empty lines there (three or four
blank lines show one empty line, five or six show two). You can type in an empty line or remove it with BackSpace.
Empty lines made by pressing Enter twice after a paragraph are also saved (one empty line is saved as two blank lines).
Other apps such as GitHub show any number of blank lines as a single paragraph break.

## Tables

Type something like `|Header 1|Header 2|` and press Enter to make a table (a header row and one empty row are created).
You can also right-click → "Insert Table…" and specify the number of rows (including the header row)
and columns, such as "3x3", to create an empty table (it is created after the paragraph you right-clicked; on an empty paragraph,
that paragraph becomes the table).

- **Tab** / **Shift+Tab**: move to the next / previous cell (the text in that cell is selected). Pressing Tab in the last cell adds a row.
- **Enter**: moves to the cell below (in the last row, moves to the paragraph after the table).
- **Shift+Enter**: inserts a line break inside the cell (saved as `<br>`).
- **Up** / **Down**: in a cell with several lines, moves between the lines. On the top / bottom line, moves to the cell
  above / below (in the first / last row of the table, moves to the paragraph before / after the table). When you
  enter a table with Up / Down from the paragraph before or after it, the cursor goes to the cell at the same horizontal position.
- **Ctrl+Enter**: inserts a row below.
- Right-click on a table cell to insert or delete rows and columns, copy the table, or delete the table.

## Excel and other apps

- **Pasting from Excel**: copy a range in Excel and paste it to make a table (the first row becomes the header row).
  Images in the range are pasted too. Tab-separated text is also pasted as a table.
- **Pasting into Excel**: right-click → "Copy for Excel" copies the selected headings, paragraphs,
  list items, and so on in a form that Excel pastes one line per cell, keeping bold and other formatting. In a table,
  the selected range of cells is copied. Right-click → "Copy Table" on a table cell copies the whole
  table with borders. Images can be pasted too (they are written out as temporary files, so paste soon after copying).
  In Excel, images may overlap the text in the rows below. Images in a table may not
  paste into Excel.
- **Normal copy** (`Ctrl+C`): pastes into other apps such as Word with headings, tables, and other formatting.
  Between mdevc editors, content pastes with its headings, lists, tables, and other formatting intact.

## Images

Besides the `![description](images/a.png)` form, images written as an HTML tag such as `<img src="images/a.png" width="200">`
are also shown. Images with a relative path are shown relative to the folder of the open file (images written with an
absolute path such as `C:\...` are not shown).

You can paste an image from the clipboard (such as a screenshot) with `Ctrl+V`. A pasted image is saved
**right away**, in a `<file name>.images` folder next to the file you are editing, with a name such as
`clipboard_image_1.png` (if a file with the same name exists, a number is added so that it does not overwrite it).
You cannot paste images into a new file that has never been saved. After pasting, the line is broken after the image and
the cursor moves to the start of the next line (inside a list item or a table cell, the line break stays in the same item or
cell; in a heading, a new paragraph is added after the heading).

Double-click an image, or right-click → "Open Image", to open it in the default Windows app for images
(such as Photos).

To change the display size of an image, right-click → "Image Size" and choose a percentage of the original size
(25% to 200%). The size is saved as `width`, as in `<img src="images/a.png" alt="description" width="320" />`, so the
image has the same size on GitHub, in the VS Code preview, and in other apps. "100% (Original Size)" removes the size and
returns the image to the `![description](images/a.png)` form. Images sized with `style="zoom:50%;"` are also
shown at that size.

Images are shown with one pixel of the image as one pixel on the screen (1.5 pixels when the Windows scale is 150%),
the same as GitHub and web browsers. Screenshots taken on a scaled screen therefore look larger than the original; use
"Image Size" to make them smaller.

## Links

Links are shown in blue with an underline and open with a **click** (no need to hold Ctrl). To edit the text of a link,
move the cursor with the arrow keys. When you hover over a link, its target is shown in the status bar.

- `http://`, `https://`, and `mailto:` links: open in the default browser or mail app.
- An email address written as plain text (`name@example.com`) is also shown as a mailto link (as on GitHub;
  it is saved as written, without `< >`). When you type one, it becomes a link when you type a space or punctuation
  after it, or press Enter.
- A URL written as plain text (one that starts with `http://` or `https://`, such as `https://example.com`) is also
  shown as a link in the same way, and is saved as written. A punctuation mark (such as `.` or `,`) right after the URL
  is not part of the link.
- `#heading` links: move to that heading in the document.
- Links to a file with a relative path (such as `other.md` or `LICENSE.txt`): open that file in another VS Code tab
  (Markdown files open in mdevc, and other files open in the usual VS Code editor).

Right-click a link → "Link" for these commands (same as mde):

- **Open Link**: opens the link, just like clicking it.
- **Copy URL**: copies the link's URL.
- **Edit Link…**: lets you enter a new URL for the link (the link text stays the same).
- **Remove Link**: removes the link and leaves plain text.

## Outline

The "mdevc Outline" view in the Explorer (side bar) of VS Code lists the headings of the current file with their
hierarchy (it is shown only while you are looking at an mdevc editor). Click a heading to move to that position in the
editing area. This is handy for quickly finding your way around a long document.

Headings that have lower-level headings can be collapsed by clicking the "›" at the left (click again to
expand). The button at the top right of the view collapses all headings at once. The collapsed state is kept while you
edit and when you switch to source mode.

While you are searching, the headings that contain matches are emphasized, and the heading of the current match is selected.

The standard VS Code "Outline" view cannot show the headings of the mdevc editor (a limitation of VS Code).

## Find and replace

**Ctrl+F** (find) and **Ctrl+H** (replace) show the find and replace bar at the top right of the screen (it works like
find in the VS Code text editor). If you select text before opening it, that text is entered as the search text.
It searches as you type and shows "current match / number of matches". The current match is shown in orange,
and the other matches in yellow.

| Operation | Keys / buttons |
|---|---|
| Find next / find previous | `Enter` / `Shift+Enter` (`F3` / `Shift+F3`, the ↓ / ↑ buttons) |
| Show / hide the replace box | The "›" button at the left (`Ctrl+H` also shows it) |
| Replace and find next | `Enter` in the replace box (the "Replace" button) |
| Replace all | `Ctrl+Alt+Enter` (the "Replace All" button) |
| Match case / whole word / regular expression | `Alt+C` / `Alt+W` / `Alt+R` (the "Aa", "ab", ".*" buttons) |
| Close | `Esc` (the ✕ button) |

Replace all works on the Markdown source (so `**`, link URLs, and so on are also replaced).
The result becomes an unsaved change.

**Ctrl+Shift+F** (Find in Files) and **Ctrl+Shift+H** (Replace in Files) of VS Code also work as usual.
Replacements are shown immediately in any open mdevc editor. However, when you open a file from the search results,
the editor does not move to the match (it shows the start of the file). To see the match, find it with the find and
replace bar (Ctrl+F).

## Source mode

The "Show Source" button in the status bar (or right-click → "Switch to
Source Mode") switches to a mode where you edit the Markdown source as it is. Use it when you want to edit the text in
bulk without worrying about formatting. The "Show Markdown" button in the status bar (or right-click →
"Switch to Markdown Mode") brings back the normal view.

When you switch, the paragraph you were looking at stays at the top of the screen. Saving and find and replace
also work in source mode.

## Settings

In VS Code, open File > Preferences > Settings (`Ctrl+,`) and search for "mdevc" to change the following settings.
Changes are applied immediately to all open editors.

| Setting | Description |
|---|---|
| Language | "Auto" (default; follows the VS Code display language: Japanese if it is Japanese, otherwise English), "日本語" (Japanese), or "English". Changes the language of the editor, its messages, and this help |
| Doc Style | "GitHub style" (default), or "VS Code style", which resembles the Visual Studio Code Markdown preview (14px Segoe UI, a thin line under headings, links without underlines, code in red, tables without vertical lines, etc.) |
| Text Color | "Sharp" (default; almost black), or "Easy on the eyes", a slightly lighter gray that looks thinner (with a dark theme, a light color and a slightly darker color, respectively) |
| Doc Width | "Readable width (max 884px)" (default; the text is centered with a maximum width of 884px), or "Fit to the editor width" (for example, to show tables with many columns wider) |
| Soft Break | "Do not break until a blank line" (default) or "Break lines as in the source" (see [Line breaks within a paragraph](#line-breaks-within-a-paragraph)) |

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Ctrl+S` | Save |
| `Ctrl+F` / `Ctrl+H` | Find and replace bar |
| `F3` / `Shift+F3` | Find next / find previous (while the find and replace bar is open) |
| `Ctrl+Z` / `Ctrl+Y` (`Ctrl+Shift+Z`) | Undo / redo |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | Cut / copy / paste |
| `Ctrl+A` | Select all |
| `Ctrl+B` / `Ctrl+I` / `Ctrl+U` | Bold / italic / underline |
| `Alt+Shift+5` | Strikethrough |
| `` Ctrl+Shift+` `` | Inline code |
| `Ctrl+Shift+V` | Paste without formatting |
| `Enter` (in a table) | Move to the cell below |
| `Up` / `Down` (in a table) | Move between the lines in a cell (from the top / bottom line, move to the cell above / below) |
| `Ctrl+Enter` (in a table) | Insert a row below |
| `Tab` / `Shift+Tab` | Indent / outdent (lists), next / previous cell (tables) |
| `Shift+Enter` | Line break inside a paragraph, list item, or table cell |
| `Ctrl++` / `Ctrl+-` / `Ctrl+0` | Zoom in / zoom out / reset zoom to 100% (Ctrl+mouse wheel also zooms) |
| `F12` | Developer tools for the editor (for troubleshooting) |

Keys not listed above (`Ctrl+P`, `Ctrl+Tab`, `Ctrl+W`, `Ctrl+Shift+P`, `F5`, etc.)
work as VS Code shortcuts.

## Troubleshooting

- If something does not work as expected, save the file, then close the tab and open the file again.
- The log is shown in VS Code under View > Output (`Ctrl+Shift+U`) by choosing "mdevc".
- Press **F12** in the editor to open the developer tools of the editor (for investigating the editor itself).
