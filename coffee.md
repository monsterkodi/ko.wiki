<!---
#    0000000   0000000   00000000  00000000  00000000  00000000
#   000       000   000  000       000       000       000     
#   000       000   000  000000    000000    0000000   0000000 
#   000       000   000  000       000       000       000     
#    0000000   0000000   000       000       00000000  00000000
--->

evaluates coffee-script code and prints the result in the terminal.

it is nice to do quick math calculations or other single line tasks.

code execution can take place in the main or the window process:

- if the code is evaluated in the main process ...
    - indexer internals and electron BrowserWindows are accessible via the global **main** object.
    - results are persistent for the lifetime of the application

- if the code is evaluated in the window process ...
    - window internals are accessible globally, e.g. editor.lines() will print the current editor text.
    - results are persistent for the lifetime of the window

in both cases the coffee-script environment has ...
- common Math methods referenced on the global level
- some commonly used modules required

![coffee](img/coffee.png)

shortcuts
- **⌥C** to activate coffee-script input in window process
- **⌥⇧C** to activate coffee-script input in main process
- **^return** evaluate current editor buffer of selection in window process
- **^⇧return** evaluate current editor buffer of selection in main process