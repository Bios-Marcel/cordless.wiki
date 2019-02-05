The editor is a custom written widget and builds on top of the `tview.TextView`. It utilizes regions and highlighting in order to implement the complete selection behaviour.

Currently it is not a finished widget. Here is list of shortcuts and replacements for the ones that haven't been implemented as of now.

| Action | Shortcut | Notes |
| - | - | - |
| Delete left | <kbd>Backspace</kbd> | |
| Delete Right | Not yet implemented | Will be on `Delete` |
| Delete Selection | <kbd>Backspace</kbd> | Will alternatively be on `Delete` |
| Select all | <kbd>Ctrl+A</kbd> | |
| Jump to beginning | <kbd>Ctrl</kbd>+<kbd>A</kbd> -> <kbd>Left</kbd> | Will be replaced by `Pos1` |
| Jump to end | Ctrl+A -> Right | Will be replaced by `End` |
| Select word to left | Ctrl+Shift+Left | |
| Jump one word to the left | Ctrl+Left | |
| Select word to right | Ctrl+Shift+Right | |
| Jump one word to the right | Ctrl+Right | |
| Send message | Alt + Enter (Doesn't work well on windows) | Replacement needs to be decided on |
