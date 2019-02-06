The editor is a custom written widget and builds on top of the `tview.TextView`. It utilizes regions and highlighting in order to implement the complete selection behaviour.

Currently it is not a finished widget. Here is list of shortcuts and replacements for the ones that haven't been implemented as of now.

| Action | Shortcut | Notes |
| - | - | - |
| Delete left | <kbd>Backspace</kbd> | |
| Delete Right | Not yet implemented | Will be on `Delete` |
| Delete Selection | <kbd>Backspace</kbd> | Will alternatively be on `Delete` |
| Select all | <kbd>Ctrl+A</kbd> | |
| Jump to beginning | <kbd>Ctrl</kbd>+<kbd>A</kbd> -> <kbd>Left</kbd> | Will be replaced by `Pos1` |
| Jump to end | <kbd>Ctrl+A</kbd> -> <kbd>Right</kbd> | Will be replaced by `End` |
| Select word to left | <kbd>Ctrl+Shift+Left</kbd> | |
| Jump one word to the left | <kbd>Ctrl+Left</kbd> | |
| Select word to right | <kbd>Ctrl+Shift+Right</kbd> | |
| Jump one word to the right | <kbd>Ctrl+Right</kbg> | |
| Send message | <kbd>Alt+Enter</kbd> (Doesn't work well on windows) | Replacement needs to be decided on |
