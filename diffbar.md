<!---
# 0000000    000  00000000  00000000  0000000     0000000   00000000   
# 000   000  000  000       000       000   000  000   000  000   000  
# 000   000  000  000000    000000    0000000    000000000  0000000    
# 000   000  000  000       000       000   000  000   000  000   000  
# 0000000    000  000       000       0000000    000   000  000   000  
--->

ko displays git diff status in the line numbers:
- red: deleted lines
- green: changed lines
- blue: inserted lines

#### revert to commit 

press **`⌘U`** to revert all lines with a cursor to previous git commit.

this feature should only be used on unmodified buffers since the differences shown are 
relatative to the file on disk.
