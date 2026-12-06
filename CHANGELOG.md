# Change Log

## 1.0.10

* Enter in the last row of a table inside a list item now adds the next item (the same as mde). If the item has more text after the table, the cursor moves there as before.
* The README now introduces mdevs, the same editor for Visual Studio.

## 1.0.9

* Show URLs written as plain text (starting with `http://` or `https://`) as links, as on GitHub. They are saved as written. A typed URL becomes a link when you type a space or punctuation after it, or press Enter.

## 1.0.8

* Fix tables inside list items turning into plain text after editing the list, saving, and reopening the file (a blank line is now written before and after the table).
* Keep the blank lines between list items when saving an edited list.
* Add space above tables inside list items.
* Below-right of a table inside a list item, Enter adds the next item and Shift+Enter adds a line in the item.
* Enter in the last row of a table inside a list item moves to the next item (or below the list).
* Insert Table and pasting a table inside a list item now put the table in that item.
* Show a line that contains only an image on its own line, even with "Do not break until a blank line".

## 1.0.7

* Links to files open in a new VS Code tab instead of replacing the current tab.
* Fix a browser also opening with "This site can't be reached" when a link is clicked.
* Fix "This link cannot be opened" for links to non-.md files (such as LICENSE.txt); they now open in the usual Visual Studio Code editor.

## 1.0.6

- Show runs of 3+ blank lines in the source file as empty lines.

## 1.0.5

- Add an example of table check boxes and Excel copy and paste, with screenshots, to the README.

## 1.0.4

- Right-click an image for Image Size to resize it (25% to 200% of the original size). The size is saved as a `width` attribute, so the image has the same size on GitHub and in other Markdown apps. "100% (Original Size)" returns the image to the `![text](path)` form.
- Fixed: the size of images sized with `style="zoom:50%;"` was ignored.

## 1.0.3

* Replace the README screenshots with language-specific ones.

## 1.0.2

- Tables: Up / Down in a cell with several lines moves between its lines, and from the top / bottom line to the cell above / below. Entering a table with Up / Down from the paragraph before or after it goes to the cell in the same column.
- Tables: Enter moves to the cell below (out of the table from the last row). Shift+Enter breaks the line inside a cell (saved as `<br>`).
- Typing `[text](URL)`, `<https://...>`, or `<name@example.com>` turns it into a link.
- Right-click a link for Open Link, Copy URL, Edit Link…, and Remove Link.
- "Back to Top" is now at the top of the right-click menu.
- After pasting an image, the cursor moves to the next line.
- Fixed: formatting with spaces at its edges, overlapping formatting, and bold + italic could be saved in a form that did not read back the same.
- Fixed: joining a paragraph to a heading with BackSpace or Delete changed the font size.
- Fixed: `_italic_` was rewritten as `*italic*`, and `*` / `_` inside inline code were read as formatting.
- The help now covers every operation.

## 1.0.1

* Improve the README.

## 1.0.0

- Initial release.
