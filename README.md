
# Laneway

A Kanban board in one HTML file, built as practice for the Clone Hackathon. No framework, no build step.

## Features
- Add, rename and delete lists; add, edit and delete cards
- Drag and drop with a mouse; on touch screens, move a card with the List menu inside it
- Search and label filter
- Undo and redo (last 50 changes)
- Saved in the browser with localStorage

## Keyboard
| Keys | Action |
| --- | --- |
| `/` | Search |
| `Tab`, `Enter` | Focus and open a card |
| `Alt` + arrows | Move the focused card |
| `Ctrl/Cmd` + `Z`, add `Shift` | Undo, redo |

## Run
Open `index.html` in a browser.

## Limits
Data stays on one device. No accounts or sync. Undo history is cleared on reload.

## AI disclosure
The initial code and README were written with Claude.
