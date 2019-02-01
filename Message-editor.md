The editor is a custom written widget and builds on top of the `tview.TextView`. It utilizes regions and highlighting in order to implement the complete selection behaviour.

Currently it is not a finished widget. Here is list of shortcuts and replacements for the ones that haven't been implemented as of now.

| Action | Shortcut | Notes |
| - | - | - |
| Delete left | Backspace | |
| Delete Right | | Will be on `Delete` |
| Delete Selection | Backspace | Will alternatively be on `Delete` |
| Select all | Ctrl+A | |
| Jump to beginning | Ctrl+A -> Left | Will be replaced by `Pos1` |
| Jump to end | Ctrl+A -> Right | Will be replaced by `End` |
| Select word to left | Ctrl+Shift+Left | |
| Jump one word to the left | Ctrl+Shift+Left -> Left | Will be replaced by `Ctrl+Left` |
| Select word to right | Ctrl+Shift+Right | |
| Jump one word to the right | Ctrl+Shift+Right -> Right | Will be replaced by `Ctrl+right` |
| Send message | Alt + Enter (Doesn't work well on windows) | Replacement needs to be decided on |
