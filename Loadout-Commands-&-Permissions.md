# Loadout Commands & Permissions

## Admin Permissions
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; All plugin permissions: **infected.\***<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; All loadout permissions: **infected.loadout.\***

## Loadout Sub Commands (/loadout)

**Note: the infected command can be shortened to "in"**
> Example: /lo create

### /loadout
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will just give a list of the sub commands.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This permission is needed to run any sub commands.

### /loadout create
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout create/c [name]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.create**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will create a loadout with the specified name.

### /loadout delete
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout delete/del [name]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.create**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will delete a loadout with the specified name.

### /loadout save
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout save [name]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.save**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will save the user's entire inventory, including armor, to the specified loadout.<br>

### /loadout give
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout give [player name (optional)] [loadout name]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.give**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will give the specified loadout to the specified player.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If no player is specified, the loadout will be given to the user.

### /loadout list
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout list/l**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.list**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Lists all loadouts.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Shift click the name to paste loadout name to chat.

### /loadout setPlaceholder
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout setPlaceholder/sp [name]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.setplaceholder**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sets item in main hand as the loadout's placeholder in the loadout menu.<br>

### /loadout setDescription
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout setDescription/sd [loadout name] [description]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.setdescription**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sets the loadout's description in the loadout menu to the new one given.<br>

### /loadout setType
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout setType infected(i)/survivor(s)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.settype**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sets who can see/use the specified loadout in the menu.<br>

### /loadout setPerm
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout setPerm/perm [loadout name] [permission]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.setperm**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sets the custom permission node for the specified loadout.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If no permission is set it will default to loadout type.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Note: use-custom-loadout-perms must be set to true in config.yml for this to work.**

### /loadout setPrice
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Usage: **/loadout setPrice/price [loadout name] [price]**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Permission Node: **infected.loadout.setprice**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sets the price for the specified loadout.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Note: loadout-prices be set to true in config.yml for this to work.**