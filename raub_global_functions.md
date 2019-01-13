The file, raub_global_functions.lua, adds some new, useful functions to the global environment.

***

# AddAllResourcesAt
SERVER AddAllResourcesAt( name, path="GAME" )
## Description
This function recursively adds all resources at the supplied location and follows all directories it contains. This is convenient for getting clients to download content that is part of a gamemode or addon; you can use a pattern that uses the gamemode's or addon's name without having to specify every single resource. For example, if I have a gamemode called Attack of the Mimics, and I want all clients to download all sounds for it, I can call the following:
> AddAllResourceAt("sound/attack_of_the_mimics/*")

The function returns a table of strings, which are the file-paths of every resource it added.
## Arguments
* name : String
* path : String
## Returns
* filelist : Table