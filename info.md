<!---
#   000  000   000  00000000   0000000 
#   000  0000  000  000       000   000
#   000  000 0 000  000000    000   000
#   000  000  0000  000       000   000
#   000  000   000  000        0000000 
--->
## info
at the right end of the commandline (above the editor minimap) some useful numbers are displayed:

![info](md/info.png)
- top row:
    - cursor column
    - [cursors]
    - [selections]
    - [highlights]
    - indexed classes
    - indexed functions
- bottom row:
    - cursor line
    - line count
    - indexed files
    - indexed words

when clicking on these numbers:
- cursor column|line
    - set cursor to column|line 0
- line count
    - set cursor to last line     
- selections|highlights|cursors
    - clear the selections|highlights|cursors
- indexed classes|functions|files|words
    - run the term command classes|funcs|files|words
