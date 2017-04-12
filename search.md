<!---
#    0000000  00000000   0000000   00000000    0000000  000   000
#   000       000       000   000  000   000  000       000   000
#   0000000   0000000   000000000  0000000    000       000000000
#        000  000       000   000  000   000  000       000   000
#   0000000   00000000  000   000  000   000   0000000  000   000
--->
the search command searches all files in the current project

the main mode searches case insensitive

#### subcommands
- **⌘⇧F**   case   insensitive
- **^⇧F**   case   sensitive
- **⌥⇧F**   regexp insensitive
- **^⌥⇧F**  regexp sensitive
    
#### editing search results

will ...

- mark them for saving
- changes are propagated immediately to all open files
- **⌘S** (while the search-results view has focus) will save all pending changes in open **and** closed files
- deleting lines from the search results will **not** remove them from their original files
- changes from the editor are not yet propagated to old search results
    - this means: only edit and save **fresh** search results!
- this is a very powerful feature but not tested thoroughly yet and probably not working correctly in all cases!
- use at your own risk! backup your files!

![search](img/search.png)


