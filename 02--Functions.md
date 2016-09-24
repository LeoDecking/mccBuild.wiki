You can use `//YOURFUNCTION()` to execute the commands of another .mcc file in the same folder, or in subfolders with `//FOLDER\FUNCTION()`.
You can use this in another command too, like `/execute @a[m=1] ~ ~ ~ //reset()`.
If you've used conditional commands inside the function, in this case `reset.mcc`, every executor has it's own successCount.

Example:

main.mcc
```bash
#INIT
/say hi
#MAIN
/execute @a[m=1] ~ ~ ~ //reset()
```
reset.mcc
```bash
#INIT
/say this
will be said too
#MAIN
/testfor @e[type=Sheep,r=5]
c/gamemode 0 @p
#REMOVE
/kill @e[type=Sheep]
```
This will set the gamemode of every player, which is near to a sheep, to survival. When you remove the commandblocks, every sheep will be killed.