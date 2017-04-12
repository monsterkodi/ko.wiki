<!---
#   000000000  00000000  00000000   00     00
#      000     000       000   000  000   000
#      000     0000000   0000000    000000000
#      000     000       000   000  000 0 000
#      000     00000000  000   000  000   000
--->
## term

- **⌘T** to activate pseudo terminal input

special commands
- **alias**
    - without argument: list aliases
    - with one argument: clear alias
    - with two arguments: set alias
- **history**
    - without argument: list command history
    - !! to repeat last command
    - !n to repeat command with id n
    - !~n to remove command with id n
- **classes**
    - list coffee-script classes and their methods
    - click on result jumps to definition
- **funcs**
    - list coffee-script functions and methods
    - click on result jumps to definition
- **files**
    - list indexed project files
    - click on result opens file
- **words**
    - list indexed words
    - click on word starts search command

classes, funcs, files and words results can be filtered by adding arguments

all other commands are passed to a child process running bash
- only works for commands that terminate!

![terminal](md/terminal.png)
