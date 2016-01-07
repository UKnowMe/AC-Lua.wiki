Handler functions are called by the server when specific functions can be blocked. A `B` before the function signature means that returning `PLUGIN_BLOCK` will prevent the event from happening.

**`onInit()`**  
this function is called when the Lua mod is initialized - either by server startup or by the `/serverextension lua::reload` admin command  
`B `**`onPlayerSpawn(int cn)`**  
this function is called when a requests spawning permission  
**`onPlayerWeaponChange(int cn, int new_weapon)`**  
this function is called after the client changed the weapon  
**`onPlayerShoot(int cn, int gun, table to)`**  
this function is called before a clients shoots, with the x, y and z target  
**`onPlayerShootAfter(int cn, int gun, table to)`**  
same as `onPlayerShoot`, but afther the client actually shot  
`B `**`onPlayerItemPickup(int cn, int item_type, int item_id)`**  
this function is called when a player requests an item pickup, i. e. walks over an item  
**`onPlayerItemPickupAfter(int cn, int item_type, int item_id)`**  
this function is called after a player picked up an item  
**`onPlayerWeaponReload(int cn, int gun)`**  
this function is called when the player reloads the gun  
**`onPlayerGetAkimbo(int cn)`**  
this function is called when a player picks up an Akimbo. Note that it is also possible to filter in `onPlayerItemPickup` on `item_type` `I_AKIMBO`  
**`onPlayerDisconnect(int cn)`**  
this function is called when a player disconnects from the server