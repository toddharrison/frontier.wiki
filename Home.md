    Feel free to explore the frontier!

Frontier is a CanaryMod plugin that will delete server anvil data files that are outside of a specified range on server startup (or on command). This reduces the overall size of your worlds while still allowing your players to explore as far as they want to their hearts content. After the server restarts, anything they built or destroyed outside of the civilized area will be restored automatically to pristine condition.

## How it works:
Frontier is a basic region file purging tool. When you enter your desired maintainable world coordinates, Frontier will automatically round up to the next valid region boundary for you. Once your managed area coordinates are entered, Frontier will automatically remove any newly generated regions each time your server restarts (or manually see below).

**Note:** it might be helpful to consider region map sizes when determining where you want your managed world to be. A region is 512 x 512 blocks but remember, the center block in Minecraft is 0,0. So for instance, a 2x2 region map around the 0,0 coordinate would look like this in coordinates:

    min x and z = -512 -512  max x and z = 511 511

If you don't want to calculate it exactly, guess lower and Frontier will simply round up to the exact region boundary for you.

## Setup walk through
Place the `frontier.jar` into your plugins folder and start your server (or `/reloadplugin Frontier` if your server is already running)

Check that Frontier installed correctly by doing a `/frontier info`. You should see this message "There is no frontier in this world".

Make sure you're in the world you want to set and enter the coordinates that you want set for your managed world using `/frontier set (min x) (min z) (max x) (max z)`

That's it. Try another `/frontier info` and you should see the coordinates of your managed world. The next time your server is restarted, the extra region files generated outside this area will be purged.

## Optional Reset Method
If you would prefer to reset the frontier without resetting the server, you can issue the following commands from the server console:

    unloadworld world_DOMAIN
    /frontier reset (from within the game only)
    reloadworld world_DOMAIN

**WARNINGS:**
* If the version of the server world and current minecraft platform are not the same, the generated areas of the frontier will not match.
* Where the boundary meets is a 6 block "alley" or "dead zone". Occasionally no trees or plants are reset in this area.