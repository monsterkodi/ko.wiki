<!---
#   000000000  00000000  00000000   00     00
#      000     000       000   000  000   000
#      000     0000000   0000000    000000000
#      000     000       000   000  000 0 000
#      000     00000000  000   000  000   000
--->

![terminal](img/terminal.png)

**`⌘,`** activates the pseudo terminal

#### special commands
- **alias** [[name] command]
    - without argument: list aliases
    - with one argument: clear alias
    - with two arguments: set alias
- **history** [!...]
    - without argument: list command history
    - !! to repeat last command
    - !n to repeat command with id n
    - !~n to remove command with id n
- **stop**
    - kills the bash process and its child processes
    - spawns a new bash process
- **headers** [on|off]
    - turns ascii-header mode on or off
- **class** [regexp]
    - list coffee-script classes and their methods
    - click on result jumps to definition
- **func** [regexp]
    - list coffee-script functions and methods
    - click on result jumps to definition
- **file** [regexp]
    - list indexed project files
    - click on result opens file
- **word** [regexp]
    - list indexed words
    - click on word starts search command

#### regexp

**class**, **func**, **file** and **word** results can be filtered by adding an regular expression argument.

e.g. `class Term|Command` will list classes which contain the words Term or Command:
- Term
- Terminal
- Command
- Commandline

`class Term$|Command$` would only list 

- Term
- Command

#### bash

all other commands are passed to a child process running `bash`. 

