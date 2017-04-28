<!---
#    0000000   0000000   00     00  00     00   0000000   000   000  0000000    000      000  000   000  00000000
#   000       000   000  000   000  000   000  000   000  0000  000  000   000  000      000  0000  000  000     
#   000       000   000  000000000  000000000  000000000  000 0 000  000   000  000      000  000 0 000  0000000 
#   000       000   000  000 0 000  000 0 000  000   000  000  0000  000   000  000      000  000  0000  000     
#    0000000   0000000   000   000  000   000  000   000  000   000  0000000    0000000  000  000   000  00000000
--->

the commandline operates in different modes:
- **[open](./open)**
- **[goto](./goto)**
- **[find](./find)**
- **[search](./search)**
- **[browse](./browser)**
- **[term](./terminal)**
- **[coffee](./coffee)**
- **[macro](./macro)**

some commands have submodes that slightly change the original behavior.
for example the **open** command has the submode **new window** which opens a file in a new window instead of the current one.

clicking on the command name lists all modes and their shortcuts:
    
![commandline](img/commandline.png)

#### shortcuts for moving the commandline:
- **`^up|down`** move commandline up|down
- **`⌘up|down`** move commandline to top|bottom of window
- **`⌥up|down`** move commandline a quarter of window up|down

#### command history

each mode keeps it's own history.

press **`up`** to select the previous history item.