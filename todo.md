#### todo/ideas

- debugger
    - filter funcs, nulls?
    - remove breakpoint when deleted in browser
    - store breakpoints in debugger to prefs
    - retrieve breakpoints from debugger on opening file
    - update moved breakpoints to debugger before save
    - debug command

- tabs
    - display git status?
    - disable drag of single tab

- fix meta 'class' not opening new file

- browser
    - display git status somehow
    - term command: .name 
    - remember browsed objects
    - drag and drop between windows?

- debugger
    - make browser more usable
        - delete or deactivate breakpoints
        - minimize first column size
    - show current program pointer as arrow in meta
    - store breakpoints in debugger to prefs
    - update moved breakpoints to debugger before save
    - set breakpoint in debugged window from debugger window
    - display breakpoints of debugged window in debugger window

- fix meta 'class' sometimes not opening new file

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
