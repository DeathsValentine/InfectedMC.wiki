# Infected Commands & Permissions

## Admin Permissions
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; All sub permissions of infected: **infected.infected.\***<br>

## Infected Sub Commands (/infected)

**Note: the infected command can be shortened to "in"**
> Example: /in games

### /infected
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will just give a list of the sub commands.

### /infected start
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected start**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.start**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will immediately start a game.
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Must be in the same world as the game you want to start, and there must already be a queue in progress.

### /infected end
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected end**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.start**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will immediately end the game. No rewards will be given.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Must be in the same world as the game you want to end.


### /infected addSpawn
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected addSpawn/as [infected(i)/survivor(s)/default(d)] [label (optional for first spawn)] [overwrite (optional)]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.addspawn**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will add a spawn of the entered type.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A label must be provided for infected and survivor spawns unless it is the first spawn being set.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The first survivor and infected spawns will be default labeled to "first" if no label is given<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "Overwrite" is an optional argument if you want to overwrite a currently defined spawn.

### /infected delSpawn
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected delSpawn/ds [infected(i)/survivor(s)/default(d)] [world name] [label (optional)]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.delspawn**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will delete the specified spawn from the specified world.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If no label is specified, all spawns of entered type will be deleted from that world.<br>

### /infected join
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected join/j [map name (optional)]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.join**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Add the player to the specified queue and teleport them to the map's default spawn.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If no map is specified they will be taken to the first open queue.<br>

### /infected setLobby
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected setLobby/sl [world name (optional)]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.setlobby**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will add the world to the list of lobbies.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If no world is specified, the world the player is currently in will be added.<br>

### /infected delLobby
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected delLobby/dl [world name]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.dellobby**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will delete the specified lobby from the list of lobbies.<br>

### /infected listLobbies
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected listLobbies/ll**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.listlobbies**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will list all set lobbies.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Shift click the name to paste it into chat.

### /infected setWorld
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected setWorld/sw [world name (optional)]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.setworld**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will set the specified world as a game map.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If no map is specified, the world the player is currently standing in will be set.

### /infected delWorld
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected delWorld/dw [world name]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.delworld**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will remove the specified world as a game map.<br>

### /infected listWorlds
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected listWorlds/lw**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.listworlds**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will list all set game maps.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Shift click the name to paste it into chat.

### /infected setRole
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected setRole/sr [player] [infected(i)/survivor(s)/notplaying(np)]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.setrole**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sets specified player to specified role.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Player must be in an active game.

### /infected games
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/infected games/g**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.infected.games**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Opens map selector.<br>