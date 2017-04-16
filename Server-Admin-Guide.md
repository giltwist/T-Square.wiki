# userWhitelist.txt

In this config file, you must place the username of any player who has permission to use T-Square.  One username per line.

# blockBlacklist.txt

In this config file, each line serves as a filter to make sure that T-Square can't edit those sorts of blocks.  The filters are checked against the registry names of blocks, which should be language independent.  Examples follow:

* door - blocks all vanilla doors, including trapdoors (and probably all modded doors too!)
* _door - blocks all vanilla doors, excluding trapdoors (and probably some modded doors)
* diamond - blocks both diamond blocks and diamond ore (and anything modded with diamond in the registry name)

**IT IS HIGHLY RECOMMENDED THAT door OR _door BE PLACED ON YOUR BLACK LIST**