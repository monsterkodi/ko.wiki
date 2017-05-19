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

the differences are calculated when the file is loaded or changed on disk.
while editing, the difference markers are moved relatively, so older (saved) changes
are displayed accurately, but the newer ones only show when the file is saved.

#### toggle commit

press **`⌘U`** to toggle selected or cursor lines between committed and saved state.

click on a changed line number to toggle the whole block of changes.
hold **`^`** to toggle only the clicked line.
