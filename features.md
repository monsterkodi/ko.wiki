<!---
# 00000000  00000000   0000000   000000000  000   000  00000000   00000000   0000000
# 000       000       000   000     000     000   000  000   000  000       000     
# 000000    0000000   000000000     000     000   000  0000000    0000000   0000000 
# 000       000       000   000     000     000   000  000   000  000            000
# 000       00000000  000   000     000      0000000   000   000  00000000  0000000 
--->
**fast**
- loads large files
- keyboard centric 
- advanced editing features
- fuzzy file [opener](./open) and column based file [browser](./browser)

**[commandline](./commandline)**
- a single input field to ...
    - navigate the file system and [open](./open) files quickly
    - [find](./find) in text and [search](./search) in files
    - input [terminal](./terminal)-, [script](./coffee)- and [macro](./macro)-commands
    - [goto](./goto) lines or class/method/function-definitions
- seperate histories for each command type

**[terminal](./terminal)**
- has a minimap
- alias, history
- can echo commands as [ascii-headers](./asciiheader)
- output of commands editable/searchable

**[search](./search)**
- search for strings/regexp/glob in project files
- search results are editable
    - edits can be saved back to files
    - more powerful than conventional search and replace

**[browser](./browser)**
- column based browser inspired by the first Project Builder
- can navigate directories as well as objects
- file browser displays some common image formats
- object browser displays outerHTML of DOM elements and javascript of functions

**[diffbar](./diffbar)**
- git diff shown in line numbers
- easy to revert single or multiple lines to last commit

**[minimap](./minimap)**
- shows cursors, highlights and selections
- can be used to select large portions of text
- sets cursor by default when dragging/clicking
- it's so nice, that event the log view has a minimap :)
- easy to insert [ascii-headers](./asciiheader) that show up nicely in the minimap

**[multicursors](./multicursors)**
- a little less chaotic than some other implementations
- powerful set of keyboard shortcuts for modification of cursors

**autocomplete**
- completes words from visited files and project files
- weighted by distance to cursor and word count
- some rudimentary file completion in the commandline

**syntax highlighting**
- for coffee, cpp, h, html, js, json, md, noon, pug, py, sh, styl       
- ansi-colors in [terminal](./terminal)
- bright and dark scheme

**[coffee-script](./coffee)**
- [coffee](./coffee) REPL to execute code in window or main process 
- automatically indexes local required files
- [terminal](./terminal) commands to list classes, functions or files
- [coffee](./coffee) commands to browse classes, functions or files
- [macros](./macro) to create class templates and insert `require` or `log` statements
- autoconverts 'simple' strings when `#{}` is inserted
- removes `then` when breaking single-line `when` or `if` statements  
- adds `then` when joining line after `when` or `if` statements  
- deletes whitespace after function names when surrounding selected arguments with ()
