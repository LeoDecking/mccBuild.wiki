Use `#MAIN` to start the main part, which is executed 20 times/second.

Use `#INIT` to start the init part, which is executed once at the start.

Use `#REMOVE` to start the remove part, which is executed once when you remove the command blocks.

Example:
``` bash
#MAIN
/say this is a loop
#INIT
/say hello
#REMOVE
/say bye
```

Use `c/` to start a command, which should be executed contionally. Every other command has to be started with `/`, otherwise it will be appended to the previous command. Lines which start with `#` will be ignored.

Example:
```bash
#MAIN
/testfor @e[type=ArmorStand]
#This is a comment
c/say There are some
ArmorStands
```
