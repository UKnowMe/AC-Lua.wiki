# Available functions

## General
**`include(string filename)`**  
includes a .inc file from the lua/include directory  
**`players(bool alive_only)`**  
returns an iterator with all cns of the currently connected players  
**`spectators()`**  
returns an iterator with the cns of the currently spectating players  
**`rvsf(bool alive_only)`**  
returns an iterator with the cns of the players in RVSF  
**`cla(bool alive_only)`**  
like `rvsf(bool alive_only)`, but for CLA

## Client functions
**`authclient(int target_cn)`**    
authorizes the client with the given cn to connect to the server. Only has an effect if the player would otherwise be disconnected due to an incorrect server password.    
**`ban(int target_cn, int milliseconds = default ban time, int ban_type)`**    
bans the client with the given cn  
**`clientprint(int target_cn, string message, int exclude_cn)`**    
sends the message to the player with the given cn. Set `target_cn` to -1 to send a message to everyone. Omit `exclude_cn` if you do not want to exclude anybody.  
**`disconnect(int target_cn, int reason)`**    
disconnects the client with the given cn for the given reason  
**`dodamage(int target_cn, int actor_cn, int damage, int weapon)`**    
deals damage to the player with the given `target_cn` from the player with the given `actor_cn`. Set `target_cn` and `actor_cn` to the same value for self-damge.  
**`forcedeath(int target_cn)`**    
forces the player to death state  
**`giveitem(int target_cn, int item_type)`**    
gives an item to the player with the given cn  
**`kill(int target_cn, bool gib)`**    
kills the player with the given cn. If `gib` is true, the player is going to die with the gib effect.  
**`sendspawn(int target_cn)`**    
requests the client with the given cn to spawn  
**`spawn(int target_cn, int health, int armour, int ammo, int mag, int weapon, int gamemode, int primaryweapon)`**    
spawns the player with the given target cn and the given parameters

**`isconnected(int cn)`**    
checks if there is currently a client with the given cn connected    
**`isadmin(int cn)`**    
checks if the client with the given cn is currently in admin state

**`getammo(int cn, int weapon)`**  
gets the current ammo in reserve and in the current magazine  
**`getangle(int cn)`**  
returns the players angle in horizontal and vertical direction  
**`getarmor(int cn)`**    
gets the players current armor    
**`getdeaths(int cn)`**    
gets the number of deaths the player currently has  
**`getflags(int cn)`**  
gets the number of flags the player scored  
**`getfrags(int cn)`**    
gets the number of frags the player currently has    
**`gethealth(int cn)`**    
gets the players current health    
**`getip(int cn)`**    
gets the IP of the client with the given cn as string    
**`getname(int cn)`**    
gets the name of the client with the given cn  
**`getping(int cn)`**  
gets the current ping of the client with the given cn  
**`getpos(int cn)`**    
returns the x, y and z coordinate of the player  
**`getskin(int cn)`**  
gets the players current skin  
**`getstate(int cn)`**    
returns the client state of the client with the given cn  
**`getteam(int cn)`**  
gets the players team  
**`getvelocity(int cn)`**  
gets the players velocity in x, y and z direction  
**`getweapon(int cn)`**    
returns the weapon the player has currently selected    
