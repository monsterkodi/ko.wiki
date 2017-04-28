<!---
#    0000000   0000000   00000000  00000000  00000000  00000000
#   000       000   000  000       000       000       000     
#   000       000   000  000000    000000    0000000   0000000 
#   000       000   000  000       000       000       000     
#    0000000   0000000   000       000       00000000  00000000
--->
![coffee](img/coffee.png)

the `coffee` command evaluates coffee-script code and prints the result in the terminal.

it is nice to do quick math calculations or other single line tasks.

code execution can take place in the **main** or the **window** process:

- **`⌘⇧C`** code is evaluated in the **main** process ...
    - indexer internals and electron BrowserWindows are accessible via the global `main` object.
    - results are persistent for the lifetime of the application

- **`⌘C`** code is evaluated in the **window** process ...
    - window internals are accessible globally, e.g. editor.lines() will print the current editor text.
    - results are persistent for the lifetime of the window

in both cases the coffee-script environment has ...
- common Math methods referenced on the global level: `sin`, `floor`, `min`, `max`, ...
- some commonly used modules pre-required: `path`, `fs`, `post`, `noon`, `colors`, `electron`

#### object browser

![object browser](img/objectbrowser.png)

if the entered command starts with a dot, 
the remaining text is evaluated and the result will be shown in the object browser.

examples:
- `.` browse the global object (shortcut for the `.window` or `.global` shortcuts :)
- `.prefs.store` browse the preferences
- `.main.indexer.classes` browse raw data of indexed classes in the main process

#### browse indexer objects

![indexer browser](img/browseindexer.png)

some special commands let you browse objects from the indexer
- `class`
- `func`
- `file`
- `word`

without arguments, the whole list is loaded.
if an argument is a single letter, only items that start with that letter will be listed.
otherwise items containing the argument are included.

examples:
- `class` will list all indexed classes
- `class a z` will list only classes starting with `a` or `z` (*Apple* and *Zorro*, but not *Jazz*)
- `class edit` will list classes containing the word `edit` (*Editor* as well as *TextEditor*)

#### shortcuts

- **`⌥C`** to activate coffee-script input in window process
- **`⌥⇧C`** to activate coffee-script input in main process
- **`^return`** evaluate current editor buffer of selection in window process
- **`^⇧return`** evaluate current editor buffer of selection in main process