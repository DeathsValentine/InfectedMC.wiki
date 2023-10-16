### Overview
This plugin has 0 dependences, however, Vault is required for economy use.<br>
A separate plugin is needed as of right now in order to hide player nametags as it got in the way of removing players from the game. If it is requested in the future we will look more into it although it may not be available on all versions.

### First steps
1. Delete the placeholder game map/lobby (unless they are the exact same name as what you want) then set at least one of each by using

> /in setWorld/sW

> /in setLobby/sL

2. Next set a default spawn in the lobby and set one default spawn and at least one infected/survivor spawn in the game map using

> /in aS [infected(i), survivor(s), default(d)] [optional tag for non default spawns]

3. Next begin to configure loadouts. Create a loadout with

> /lo create/c [loadout name]

4. Then fill  your inventory (also includes your armor) EXACTLY how you want the loadout to look (it saves inventory position as well), then save the loadout to the one you just created with

> /lo save/s [loadout name]

5. Next set the loadout type (this is who can see the loadout in the loadouts menu when a game is in session) with

> /lo setType/st [infected/survivor]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5a. (Optional) If custom permissions are on in the config.yml, then you can set a custom permission node with 

> /lo setPerm/perm [permission node]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this will make the permission to see that loadout into "infected.loadout.[permission node]". <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Take care not to name it after a permission that may already exist.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5b. (Optional) If custom loadout prices is enabled in config.yml, set them with

> /lo setPrice/price [#]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5c. (Optional) If you want to change the placeholder for the loadout use

> /lo setPlaceholder/sp [loadout name]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this will make the the item appear as whatever item you are currently holding in your main hand when the player uses the loadout menu.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5d. (Optional) If you want to change the description for the loadout use

> /lo desDescription/sd [loadout name]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;this will change the description that appears of the specified loadout.