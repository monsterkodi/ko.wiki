#### todo/ideas

- don't put resolved coffee commands in history
- index 'describe' and 'it' test functions
- macro to insert color metas (like atom's pigments)

- browser
    - show one line preview for objects values in next column
    - don't navigate to file when already active
    - incremental updates from debugger
    - display git status somehow
    - display html and js in editor
    - start consecutive searches from current items
    - sort functions by line number
    - remember browsed objects

- debugger
    - make browser more usable
        - activate stacktrace on breakpoint
        - nicer stacktrace items
        - filter stacktrace items with no function name?
        - breakpoint names without dirs
        - delete or deactivate breakpoints
        - minimize first column size
    - show current program pointer as arrow in meta
    - store breakpoints in debugger to prefs
    - update moved breakpoints to debugger before save
    - set breakpoint in debugged window from debugger window
    - display breakpoints of debugged window in debugger window

- tabs
    - propagate changes to foreign inactive tabs
    - don't save on switching tabs, save state in tab instead
    - display git status?
    - disable drag of single tab
    - drag and drop between windows?

- fix too many lines in coffee output
- fix first commands in terminal (echo)
- fix meta 'class' sometimes not opening new file
- fix window list
    - list tabs with dirty state

- diffbar
    - watch .git to update when rev changes

- make jumpTo work over project boundaries

- konrad
    - refactor code
    - fix not working when started with kappo

- add javascript methods to indexer at startup (eg. getOwnPropertyNames, Object, Array, etc)

- fix broken history in prefs

- fix shift click whith multiple selections 
- highlights:
    - unhighlight words when cursor moves outside word highlights
    - highlight selection when single selection is set

- list actions instead of cheet.md in help macro
- check large file performance

- term command to list project|pkg dirs

- limit size of range for bracket matching 

#### editing
- rectangular text selection via mouse
- double click into selection: remove from selection when mod == shift 
- don't scroll when no new range added with command+d
- delete forward swallows spaces?
- when pasting text at indent level, remove leading space columns
- multicursors and indent when pasting multiple lines at single cursor in col > 0
- update cursor positions on foreign changes

#### terminal
- fix broken syntax highlighting when editing
- ls (color-ls + meta?)

#### nice to have
- resizable minimap
- macro for renaming file
- correct highlighting of multiline- and complex strings (string interpolation)
