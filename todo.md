# todo/ideas

- browser
    - hide hover item when navigating and mouse not moved
    - fix hover for files
    - nicer funcs 
        - spaces
        - indent
    - browse objects (window)
    - term command
    - coffee command (to browse objects)
    - image content
    - fix vertical scroll (active row not visible)
    - don't clear commandline on start of open command when path is set from browser
    - browse large mode command+shift+.
    - add browse to command button list
    - don't navigate to file when already active
    - use file colors in browse/commandline?

- fix horizontal scrolling in editor
- fix clicking into inactive window not immediately setting cursor?

- fix split
    - commandline vanishing on multiple jumpTo results
- seperate editor features like actions
    - test and fix coffee script then-magic
- fix prefs for split
- fix triple quote input|delete
- fix foreign edits
- fix|test search result editing

- refactor konrad code

- make jumpTo work over project boundaries
- coffee command in window process

- other windows in titlebar?
- add javascript methods to indexer at startup (eg. getOwnPropertyNames, Object, Array, etc)

- macro to show prefs
- fix broken history in prefs
- make prefs work over ipc instead of file lock

- set breakpoints in electron

- fix shift click whith multiple selections 
- highlights:
    - unhighlight words when cursor moves outside word highlights
    - highlight selection when single selection is set

- list actions instead of cheet.md in help macro
- check large file performance
- make stickySelection mode more visible (show commandline?)
- set and restore cursors when search saves

- macro to list project|pkg dirs

- limit size of range for bracket matching 

#### editing
- rectangular text selection via mouse
- double click into selection: remove from selection when mod == ctrl 
- don't scroll when no new range added with command+d
- delete forward swallows spaces?
- when pasting text at indent level, remove leading space columns
- multicursors and indent when pasting multiple lines at single cursor in col > 0
- update cursor positions on foreign changes

#### commands
- ls (color-ls + meta?)
- cat images?

#### terminal
- fix broken syntax highlighting when editing

#### nice to have
- git status in numbers
- dirty status in window list
- navigation overview as columns of minimaps (ctrl+alt+esc|up|down)
- resizable minimap
- shortcut for renaming file
- clean empty buffers on open file
- save window positions as layouts
- tail -f mode    
- customization
- correct highlighting of multiline- and complex strings (string interpolation)
