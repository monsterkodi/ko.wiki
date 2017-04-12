<!---
#    0000000   0000000   00000000  00000000  00000000  00000000
#   000       000   000  000       000       000       000     
#   000       000   000  000000    000000    0000000   0000000 
#   000       000   000  000       000       000       000     
#    0000000   0000000   000       000       00000000  00000000
--->
## coffee

evaluates coffee-script code in the main process and prints results in terminal
- since the code is evaluated in the main process ...
    - indexer internals and windows are accessible (via global **main** object)
    - results are 
        - persistent for the lifetime of the app
        - shared between windows
- the commandline input is nice to do quick math calculations or other single line tasks
- you can evaluate complex code too, just press **^enter** in the editor to evaluate its whole text

![coffee](md/coffee.png)

shortcuts
- **⌘.** to activate coffee input
- **^return** evaluate current editor buffer
