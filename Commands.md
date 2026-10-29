This mod adds multiplayer-exclusive console commands.

Write "help" into the console to see them all.
Multiplayer commands have "MP" prefix in their descriptions

"rule sv_cheats 1" to enable all commands (server-only)
"rule AllowClientCheatCommands 1" allows only local client-sided cheat commands, it does enable cheat commands for clients, commands are not synced, you must enter server console for real cheat commands like spawning and such
"adminpriv-password" to give access to server console to a client who knows the password
"adminpriv" to give access to server console to a client
"admin" to enter server console as a client (to use most cheat commands) (takes password if ur not whitelisted)
"maxplayers [number]" (default is 16)

"currentrules" to see game rules
"rule [rule name] [value]" is for:
	- enable permadeath
	- re-enable changing time speed 
	- re-enable sleeping 
	- and much more things for people to tweak the game into a better experience 
	- at the end of the file all rules are explained 
"kick [name]" to forcibly disconnect a player
also some commands that require player name as input can accept macros: 
 - "@m" (local player)  
 - "@a" (everyone)
 - "@r" (random)
 - "@c" (anyone at your cursor location (or the nearest) )
 - players can be directly referenced with their ids, like "id:0" or "id:123" 
 - so you can do "heal @a" - which heals everyone
 - or you can do "heal @c" - which heals someone at your cursor 
 - or you can do "heal ClientGuy" - which heals ClientGuy 
 - or you can do "heal id:1" - which heals ClientGuy, assuming it's their id (id is shown in the player list)

"give" command is more advanced way to spawn items. it automatically loads any guns or magazines.