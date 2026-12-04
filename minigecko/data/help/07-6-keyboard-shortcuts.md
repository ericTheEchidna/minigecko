[Back to Table of Contents](toc.md)

## 6. Keyboard Shortcuts

MiniGecko provides application-wide shortcuts plus context-specific keys inside
modal dialogs.

Global shortcuts:

| Key | Action |
| --- | --- |
| `f` | Open the file picker |
| `Ctrl+S` | Save edits to the open file (after a chip read: Save as) |
| `F12` | Save as: save the loaded data under a new name |
| `F9` | Compile the open `.pld` with Galette or WinCUPL, by its language (saves first) |
| `o` | Options: which files Galette and WinCUPL write, minimisation, Wine prefix |
| `Escape` | Leave the text you are editing, so letter keys work again |
| `s` | Open chip selection |
| `d` | Open IC operations for the selected chip |
| `p` | Find programmer: look again for a connected programmer (after plugging it in) |
| `h` | Open this manual |
| `l` | Hide or show the action log (an error or a running chip operation shows it again) |
| `y` | Copy the last command run (minipro, jedutil, Galette or WinCUPL), to paste into a terminal (see Appendix B) |
| `1` / `2` | Show the Chip / Data tab |
| `Ctrl+D` | Toggle theme |
| `Ctrl+Q` | Quit MiniGecko |
| `Ctrl+P` | Open the command palette |

Notes:

- `d` only works after a chip has been selected.

Chip selection dialog:

| Key | Action |
| --- | --- |
| `Left` / `Right` | Cycle through chip type categories (when search box is empty) |
| `Up` / `Down` | Move between results (works from the search input) |
| `Enter` | Select the highlighted device |
| `Escape` | Cancel and close the dialog |

File picker dialog:

| Key | Action |
| --- | --- |
| `Enter` | Confirm the selected file |
| `Escape` | Cancel and close the dialog |

IC operations dialog:

| Key | Action |
| --- | --- |
| `Up` / `Down` | Move between operations |
| `Enter` | Activate highlighted operation |
| `Escape` | Close the operations dialog |

Write confirmation dialog:

| Key | Action |
| --- | --- |
| `Enter` | Confirm the write |
| `Escape` | Cancel |
| `Space` | Toggle the verify-after-write checkbox |

Erase confirmation dialog:

| Key | Action |
| --- | --- |
| `Enter` | Confirm the erase |
| `Escape` | Cancel |
| `Space` | Toggle the selected checkbox |

Hex view modal:

| Key | Action |
| --- | --- |
| `Escape` | Close the hex view |
| `Up` / `Down` | Scroll one step |
| `PgUp` / `PgDn` | Scroll one page |
| `Home` | Jump to the top |
| `End` | Jump to the bottom |
