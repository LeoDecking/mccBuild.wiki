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

Save it to a file with the extension `.mcc`, then you can use `mccBuild.exe YOURFILE.mcc` to create the OneCommand which is written to output\output0.txt. If it is too long - longer than 30000 characters - 3 or more files will be created.

If you paste the command which  was generated in the output folder into a commandblock and activate it, the commandblocks will be placed.
If you want to remove all commandblocks, set the commandblock, in which you pasted the command, to unconditional and activate it.