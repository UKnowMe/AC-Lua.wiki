# Available functions

## General
**`include(string filename)`** includes a .inc file from the lua/include directory  
**`players(bool alive_only)`** returns an iterator with all cns of the currently connected players  
**`spectators()`** returns an iterator with the cns of the currently spectating players  
**`rvsf(bool alive_only)`** returns an iterator with the cns of the players in RVSF  
**`cla(bool alive_only)`** like `rvsf(bool alive_only)`, but for CLA

## Client functions
**`giveitem(int target_cn, int item_type)`** gives an item to the player with the given cn  
**`clientprint(int target_cn, string message, int exclude_cn)`** sends the message to the player with the given cn. Set `target_cn` to -1 to send a message to everyone. Omit `exclude_cn` if you do not want to exclude anybody.  
**`kill(int target_cn, bool gib)`** kills the player with the given cn. If `gib` is true, the player is going to die with the gib effect.  
**`forcedeath(int target_cn)`** forces the player to death state  
**`spawn(int target_cn, int health, int armour, int ammo, int mag, int weapon, int gamemode, int primaryweapon)`** spawns the player with the given target cn and the given parameters  
**`dodamage(int target_cn, int actor_cn, int damage, int weapon)`** deals damage to the player with the given `target_cn` from the player with the given `actor_cn`. Set `target_cn` and `actor_cn` to the same value for self-damge.  
**`disconnect(int target_cn, int reason)`** disconnects the client with the given cn for the given reason  
**`ban(int target_cn, int milliseconds = default ban time, int ban_type)`** bans the client with the given cn  
**`sendspawn(int target_cn)`** requests the client with the given cn to spawn  
**`authclient(int target_cn)`** authorizes the client with the given cn to connect to the server. Only has an effect if the player would otherwise be disconnected due to an incorrect server password.