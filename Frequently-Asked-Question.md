# It keeps saying "You do not have permission to use T-Square."

You (or a server admin for multiplayer) need to add your username to the userWhitelist.txt by following these steps:

1. Go into the root folder where Minecraft (or the server jar) is installed.  
2. Then look for a folder called "config."
3. Then, look for a folder called "T-Square"
4. Then, look for a file called "userWhitelist.txt" (if it does not exist, it will be created the first time you start your world/server)
5. Open the file, and add your username on a new line.

# It crashes every time I do stuff to doors

Minecraft has always treated doors a bit differently than other blocks.  Generally, your world will be safe, but the client gets confused when half of the door is there, but the other half isn't.  This causes nearby players to crash.  Upon reconnecting, the remaining half of doors will generally have been converted to air.  Sever admins can use the block black list feature to prevent T-Square from placing or replacing doors (or any other block, for that matter).

# No matter what I do, T-Square won't let me edit [type of block]

Chances are, it is in your block blacklist.

# In single player, it gets stuck at "building terrain"

The most common cause of this is that you've deleted some mods after making a world.  For whatever reason, they have not properly been un-registered with Forge, and T-Square gets confused about whether or not they should be blacklisted.  Either clear your block black list or start a new world.
