# Hell Worlds Reinvigorated – Speedrun Console Guide

> Unofficial notes for speedrunners. Findings were gathered from the Steam **Demo**; the full release may differ. This repository contains no game files.

GZDoom 4.8.2 console commands for practice, route-finding and checking triggers and collisions. Built from the Demo's command list; map names, item classes and script numbers can differ in the full release, so re-run the dump commands below on your version.

## Setup

Open the console with the backtick key (`toggleconsole`). To get a searchable text file of anything the console prints, wrap the command in a log:

```
logfile dump.txt
cmdlist
cvarlist
dumpclasses
listmaps
logfile
```

The last bare `logfile` closes the file. `dumpclasses <name>` filters by class, for example `dumpclasses inventory` (items, scrolls, keys) or `dumpclasses weapon`.

## Seeing collisions, triggers and geometry

GZDoom 4.8.2 has no console command that draws hitboxes. The commands below are the closest built-in tools; a real hitbox overlay would need a small ZScript mod.

| Command | What you get |
| --- | --- |
| `idmypos 1` | Shows your coordinates on screen every frame. |
| `currentpos` | Prints position and angle once; handy for noting skip coordinates. |
| `linetarget` | Prints the actor under the crosshair. |
| `dumpmapthings` | Writes every map thing with position and type to the console or log. |
| `actorlist` | Lists live actors in the level. |
| `dumptags` | Lists sector and line tags, which the map's scripts use to move floors and doors. |
| `dumpgeometry`, `dump3df`, `dumpportals`, `printsections` | Sector geometry, 3D floors, portals and map sections. 3D floors and portals are not obvious on the automap, so dump them when a wall or bridge behaves oddly. |
| `scriptstat`, `acsprofile` | Currently running ACS scripts and their cost. Shows which trigger just fired. |
| `playerinfo` | Player class and movement-related values. |
| `noclip2` | Free 3D flight through walls, useful for looking at what is behind a surface. |

Tested in game: the automap cvars `am_showtriggerlines` or `am_cheat` show nothing in this game, so they are not listed. The rest was not checked against the full release.

### Actor hitboxes with RadiusDebug (optional mod)

This repository includes a modified RadiusDebug build in [`RadiusDebug/`](RadiusDebug/). It draws a wireframe box around actors using their radius and height. It does not draw walls or map geometry.

Start the game with:

```
.\LaunchHellWorlds.exe -file .\RadiusDebug\MWR_RadiusDebug_Player.pk3
```

Then open **Options → Radius Debug Options**, pick a preset (for example "Only Monsters"), and use **Show Player Box** to switch your own box on or off. "All Actors" can be slow in this game. See [`RadiusDebug/README.md`](RadiusDebug/README.md) for details, colors, credits and the license. It is a separate mod, so ask the rules before using it in a submitted run.

## Map selection and practice commands

To jump to a map use `map <mapname>` or `changemap <mapname>`. `listmaps` prints the names your version accepts.

The commands below change the game state, so treat them as practice-only. Do not use them in a submitted run unless the category rules allow it.

| Command | Use |
| --- | --- |
| `god`, `buddha`, `notarget` | Survive or be ignored while testing a route. |
| `noclip`, `fly` | Move through walls or fly to inspect a section; combine with `currentpos`. |
| `warp <x> <y> [z]` | Teleport to coordinates (in the command list; test it on your version). |
| `give <class>`, `take <class>` | Add or remove an item. Class names come from `dumpclasses inventory`; the Demo has `ScrollFlying`, `AgilityBoots`, `ICESCROLL`, `artibomb`, `FireWallScroll`, `Orb` and the keys `KeyCrystal`, `KeyJade`, `KeyAmber`. |
| `give all` | Everything at once, in single player. |
| `summon <class>` | Spawn an actor in front of you for testing fights. |
| `puke <script>` | Run an ACS script by number to test a trigger on its own. `scriptstat` shows what is running. |
| `freeze`, `thaw` | Stop and resume world time while you look around. |
| `kill`, `resurrect` | Reset a bad attempt quickly. |
| `save`, `load`, `quicksave`, `quickload` | Practice a section from a fixed state. |

## Timing, demos and verification

Record demos for proof: `recordmap <name> <map>` starts a recording and `stop` ends it. `playdemo <name>` replays it. Turn on the timers with `hud_showtime 1`, `am_showtime true` and `hud_showtimestat 1`; `hud_showmonsters`, `hud_showsecrets` and `hud_showitems` add counters.

These cvars change speed, time or what is allowed, so agree on them in the rules before anyone submits:

| Cvar                                                   | Why it matters                                                 |
| ------------------------------------------------------ | -------------------------------------------------------------- |
| `i_timescale`                                          | Scales game speed. Must be 1.                                  |
| `turbo`                                                | Changes movement speed. Must be 100.                           |
| `sv_cheats`, `nocheats`, `allcheats`, `cl_blockcheats` | Cheat gating. Check them in the console before a run.          |
| `vid_maxfps`, `cl_capfps`                              | Frame rate cap; decide on one value for all runners.           |
| `StrafeTilt`                                           | A mod cvar from the game; confirm it does not affect movement. |

## Binds and autoexec

Put practice binds in `autoexec.cfg` next to the executable; GZDoom runs it at startup (the game's ini already points to it). Example:

```
bind F5 quicksave
bind F9 quickload
bind F6 "currentpos"
hud_showtime 1
idmypos 1
```

Remove or comment out the cheat-style binds before recording a run. You can also type any of these lines directly in the console.

## Caveats

- Everything here was taken from the Demo's command list and map data; the full release may rename maps, classes or scripts.
- Items marked "try" or "test" were not run in game.
- Which commands count as cheating is for the speedrun rules to decide, not the engine.

## Full command reference

Every command in this build's `cmdlist` (366 entries), grouped by purpose. A mark (?) means the description comes from general GZDoom knowledge and was not tested in this game. Commands tagged **cheat** are practice-only.

### Cheats and player state

| Command                      | Description                                                                                                                                                                                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `god`                        | Toggle invulnerability. **cheat**                                                                                                                                                                                                                                  |
| `god2`                       | Prints "Ultimate Degreelessness Mode ON" in game. A second god-mode variant (separate flag from `god`; the exact difference was not tested). **cheat** (?)                                                                                                         |
| `iddqd`                      | Doom-style name for `god`. **cheat**                                                                                                                                                                                                                               |
| `buddha`                     | You cannot die; health stays at 1 or above, but you still take damage. **cheat**                                                                                                                                                                                   |
| `buddha2`                    | Variant of `buddha` using a separate flag. **cheat** (?)                                                                                                                                                                                                           |
| `noclip`                     | Walk through walls and objects. **cheat**                                                                                                                                                                                                                          |
| `noclip2`                    | Like `noclip`, but you also float freely in 3D with no gravity. **cheat** (?)                                                                                                                                                                                      |
| `fly`                        | Toggle flying. **cheat**                                                                                                                                                                                                                                           |
| `land`                       | Stop flying and come back down.                                                                                                                                                                                                                                    |
| `notarget`                   | Monsters ignore you. **cheat**                                                                                                                                                                                                                                     |
| `freeze` / `thaw`            | Stop or resume the world (monsters, scripts, projectiles) while you can still move. **cheat**                                                                                                                                                                      |
| `kill`                       | Kill yourself; `kill monsters` or `kill <class>` kills others. **cheat**                                                                                                                                                                                           |
| `resurrect`                  | Bring yourself back after death. **cheat**                                                                                                                                                                                                                         |
| `mdk`                        | Instantly kills the monster you are aiming at. **cheat**                                                                                                                                                                                                           |
| `morphme <class>`            | Morph into a given class. **cheat** (?)                                                                                                                                                                                                                            |
| `powerup`                    | Give powerups. **cheat** (?)                                                                                                                                                                                                                                       |
| `give <item>`                | Give an item, weapon, ammo or `all`. **cheat**                                                                                                                                                                                                                     |
| `take <item>`                | Remove an item. **cheat**                                                                                                                                                                                                                                          |
| `setinv <item> <n>`          | Set an inventory count exactly. **cheat**                                                                                                                                                                                                                          |
| `drop <item>` / `invdrop`    | Drop an item from inventory.                                                                                                                                                                                                                                       |
| `remove <class>`             | Remove all actors of a class from the map. **cheat** (?)                                                                                                                                                                                                           |
| `summon <class>`             | Spawn an actor in front of you. **cheat**                                                                                                                                                                                                                          |
| `summonfriend`, `summonfoe`  | Spawn a friendly or hostile copy of an actor. **cheat**                                                                                                                                                                                                            |
| `summonmbf`                  | Spawn a friendly Doom dog. **cheat** (?)                                                                                                                                                                                                                           |
| `anubis`, `pullin`, `secret` | Tested in game: anubis only toggles the messages "No more Ogre Armor" and "Quake with fear!" (a joke cheat, no known gameplay effect). pullin says it is only valid from a .cfg file at startup, so use it in autoexec.cfg or not at all. secret was not recorded. |
| `special <n> <args>`         | Run a map line special directly. **cheat**                                                                                                                                                                                                                         |
| `puke <script> <args>`       | Run an ACS script by number. **cheat**                                                                                                                                                                                                                             |
| `pukename "<name>" <args>`   | Run an ACS script by name. **cheat**                                                                                                                                                                                                                               |
| `fpuke <function> <args>`    | Call an ACS function by number. **cheat** (?)                                                                                                                                                                                                                      |
| `event <name>`               | Fire a ZScript event handler event.                                                                                                                                                                                                                                |
| `netevent <name>`            | Send a ZScript network event.                                                                                                                                                                                                                                      |

### Movement, view and position

| Command | Description |
| --- | --- |
| `warp <x> <y> [z]` | Teleport to map coordinates. **cheat** (?) |
| `currentpos` | Print your position and angle. |
| `playerinfo` | Print your player class and settings. |
| `myinfo` | Print information about your own actor. (?) |
| `linetarget` | Print the actor under the crosshair. |
| `info` | Print information about the actor under the crosshair. (?) |
| `chase` | Toggle chase camera (third person). |
| `centerview` | Re-center the camera pitch. |
| `turn180` | Turn around instantly. |
| `crouch` | Toggle crouching. |
| `turnspeeds` | Set mouse-less turn speeds. |
| `spynext`, `spyprev`, `spycancel` | Switch the view to other players. Multiplayer only. |

### Maps, saves and demos

| Command | Description |
| --- | --- |
| `map <name>` | Load a map from scratch. |
| `changemap <name>` | Change to another map at the next tic, keeping the current game. |
| `open <name>` | Open a map; behaves like starting it fresh. Prefer `map`. (?) |
| `nextmap` | Exit to the next map as if you found the exit. |
| `nextsecret` | Exit to the secret map. |
| `idclev <nn>` | Doom-style level warp; use `map` instead. |
| `idmus <nn>`, `changemus <name>`, `stopmus`, `currentmusic` | Change, stop or print the playing music. |
| `restart` | Restart the current map. (?) |
| `finishgame` | Go to the ending. |
| `endgame` | Leave the current game and return to the menu. |
| `exit`, `quit` | Close the game. |
| `listmaps` | List all maps the game knows. |
| `listmapsections` | List the named sections in the current map. |
| `mapchecksum <map>` | Print a checksum of the map's data; use it to confirm everyone runs the same map version. |
| `hxvisit <map>` | Mark a hub map as visited. (?) |
| `listsnapshots` | List stored level snapshots from hub travel. (?) |
| `save <name>` / `load <name>` | Save or load a named slot. |
| `quicksave` / `quickload` | Save or load the quick slot. |
| `recordmap <name> <map>` | Start recording a demo on a map. |
| `stop` | Stop demo recording. |
| `playdemo <name>` | Play a demo. |
| `timedemo <name>` | Play a demo as fast as possible and print timing. |
| `rngseed` | Print or set the random number seed. |
| `testfinale`, `testcutscene` | Debug tests for finale and cutscene screens. (?) |
| `measureintermissions` | Debug measurement of intermission screens. (?) |

### Inventory and weapons

| Command | Description |
| --- | --- |
| `invnext`, `invprev` | Move the inventory selection. |
| `invuse` | Use the selected item. |
| `invuseall` | Use every usable item. |
| `invquery` | Print the selected item. |
| `use <item>` | Use a named item. |
| `select <item>` | Select a named item. |
| `targetinv <item>` | Select a named item in the inventory bar. (?) |
| `printinv` | Print your whole inventory. |
| `weapnext`, `weapprev`, `weapdrop` | Cycle or drop weapons. |
| `slot <n>` | Select the weapon in slot n. |
| `setslot`, `addslot`, `addslotdefault`, `weaponsection` | Assign weapons to slots (used in KEYCONF files). |
| `addplayerclass`, `clearplayerclasses`, `playerclasses` | Define, clear or list player classes. |
| `addkeysection`, `addmenukey` | Define key sections and menu keys (KEYCONF). |
| `useflechette` | Use the flechette item. Bound to 0 in the default Hexen setup; may do nothing in this game. (?) |

### Automap

| Command                       | Description                               |
| ----------------------------- | ----------------------------------------- |
| `togglemap`                   | Open or close the automap.                |
| `am_togglefollow`             | Toggle follow-player mode.                |
| `am_togglegrid`               | Toggle the grid.                          |
| `am_toggletexture`            | Toggle the textured automap.              |
| `am_zoom <n>`                 | Zoom by a factor.                         |
| `am_gobig`                    | Switch to the full-size (zoomed-out) map. |
| `am_setmark`, `am_clearmarks` | Place or clear map markers.               |
| `am_restorecolors`            | Reset automap colors.                     |
| `mapbind`, `unmapbind`        | Bind a key for automap use.               |
| `menu_automap`               | Automap options menu.                     |

### Lists, dumps and diagnostics

| Command | Description |
| --- | --- |
| `cmdlist [filter]` / `cvarlist [filter]` / `cvarlistplain` | List commands or cvars; the plain version has no color codes. |
| `listcvarswithoutdescription` | Debug: cvars missing a description. |
| `dumpclasses [name]` | Class tree, optionally filtered. |
| `dumpactors` | List all actor classes. |
| `dumpspawnables` | List classes with spawn numbers. |
| `dumpstates` | List actor states. |
| `dumpmapthings` | List every map thing. |
| `dumptags` | List sector and line tags. |
| `dumpgeometry`, `dump3df`, `dumpportals`, `dumplinktable` | Dump sector geometry, 3D floors, portals and the sector link table. |
| `dumpconversationids` | List dialogue ids. |
| `printsections` | Print map sections. |
| `actorlist` | List live actors in the level. |
| `actornum <class>` | Print an actor's editor number. (?) |
| `monster`, `items` | List monsters or items in the level. (?) |
| `monsternum`, `itemsnum`, `countitems`, `countitemsnum` | Counts of monsters or items. (?) |
| `printstats` | Print kills, items and secrets so far. |
| `utid` | Print an unused thing id. (?) |
| `scriptstat` | Running ACS scripts. |
| `acsprofile` | ACS script timing. |
| `profilethinkers` | Time spent per kind of game object. |
| `soundlist`, `soundlinks`, `playersounds`, `listsoundchannels`, `snd_status` | Sound definitions, channels and status. |
| `skins` | List player skins. |
| `listlights`, `countdecals`, `listshaders`, `listuniforms` | Lights, decals, shaders and their uniform values. |
| `teamlist`, `listbots` | Teams and bots. |
| `dir [path]` | List files on disk. |
| `wdir`, `fs_dir` | List files inside the loaded archives. |
| `md5sum <file>` | Checksum of a file; use it to verify the game files. |
| `gameversion` | Print the engine version. |
| `whereisini` | Print the path of the settings file. |
| `history` | Show the console command history. |
| `typetable` | Debug: type table. (?) |
| `printlocalized <id>` | Print a localized string. |
| `getdate`, `setdate` | Debug: date functions. (?) |
| `stat <name>` | Show a stat counter such as `fps` or render times. |

### Console, cvars and key binds

| Command | Description |
| --- | --- |
| `toggleconsole`, `clear` | Open or close the console; clear it. |
| `echo <text>` | Print text to the console. |
| `print <text>` | Print text to the screen. |
| `get <cvar>` | Print a cvar's value. |
| `set <cvar> <value>` | Set a cvar. |
| `toggle <cvar>` | Flip a boolean cvar. |
| `resetcvar <cvar>` | Reset one cvar to its default. |
| `reset2defaults`, `reset2saved`, `resetb2defaults` | Reset all cvars to defaults, to the saved ini, or reset binds. |
| `unset <cvar>` | Delete a user-defined cvar. |
| `archivecvar <cvar>` | Make a cvar save to the ini. |
| `writeini` | Save settings to the ini now. |
| `bind <key> "<cmd>"` / `unbind <key>` / `unbindall` | Bind or unbind keys. |
| `doublebind`, `undoublebind` | Bind a double-tap on a key. |
| `rebind <key>`, `defaultbind`, `binddefaults` | Rebind or restore default binds. |
| `alias <name> "<cmd>"` / `clearaliases` | Create or clear command shortcuts. |
| `exec <file>` | Run a cfg file of commands. |
| `atexit "<cmd>"` | Run a command when the game exits. |
| `logfile [file]` | Start or stop writing console output to a file. |
| `messagemode`, `messagemode2`, `say`, `say_team` | Chat input and messages. |
| `controlpreset` | Apply a control preset. |
| `vmengine <n>` | Select the script VM (interpreter or JIT). (?) |
| `gc` | Run garbage collection. |
| `error`, `error_fatal`, `crashout` | Debug: deliberately raise an error or crash. Do not use during a run. |

### Screen, HUD and messages

| Command | Description |
| --- | --- |
| `pause` | Pause the game. |
| `screenshot [file]` | Save a screenshot. |
| `sizeup`, `sizedown` | Make the view larger or smaller (status bar size). |
| `togglehud` | Hide or show the HUD. |
| `togglemessages` | Turn on-screen messages on or off. |
| `togglescoreboard` | Show or hide the scoreboard. |
| `bumpgamma` | Step the gamma setting. |
| `testblend`, `testcolor`, `testfade` | Debug tests for screen blends, colors and fades. (?) |
| `skyfog`, `changesky <texture>` | Change the sky fog or the sky texture. (?) |
| `spray <decal>` | Place a decal on the wall in front of you. |
| `flushtextures` | Reload textures. |
| `clearwallcycles`, `undocolorpic`, `clean` | Debug helpers for rendering. (?) |
| `showpop`, `ffcf`, `angleconvtest`, `test` | Undocumented debug commands; not tested. (?) |
| `bench` | Run a rendering benchmark. (?) |
| `eval <expr>` | Evaluate an expression. (?) |

### Video, rendering and audio

| Command | Description |
| --- | --- |
| `vid_setsize <w> <h>` | Set the window size. |
| `vid_setscale`, `vid_scaletoheight`, `vid_scaletowidth`, `vid_scaletolowest`, `vid_showcurrentscaling` | Pixel scaling modes and print the current one. |
| `vid_listadapters`, `vk_listdevices`, `vk_memstats` | List display adapters, Vulkan devices and Vulkan memory use. |
| `gl_portalinfo`, `r_showcaps` | Print portal and renderer capability information. |
| `clearnodecache` | Delete cached map BSP nodes. |
| `shaderenable`, `shaderuniform` | Switch a custom shader on or off, or set its uniform value. |
| `playsound <name>`, `loopsound <name>`, `playsequence <name>`, `cachesound <name>` | Play, loop or preload sounds. |
| `snd_reset`, `snd_listdrivers`, `snd_listmididevices` | Restart audio and list audio and MIDI drivers. |
| `selectenvironment`, `createenvironment`, `revertenvironment`, `savereverbs`, `reverbedit` | Reverb environment editing. |
| `playlist`, `playlistnext`, `playlistprev`, `playlistpos`, `playliststatus` | Music playlist control. |
| `setreplaygain`, `testmusicvol`, `writemidi`, `writewave` | Music volume tools and file export. |

### Menus

`openmenu <name>`, `closemenu`, `prevmenu` and `menuconsole` open or close menu screens. The `menu_*` commands each open one screen: `menu_main`, `menu_game`, `menu_options`, `menu_player`, `menu_keys`, `menu_mouse`, `menu_joystick`, `menu_gameplay`, `menu_compatibility`, `menu_display`, `menu_video`, `menu_sound`, `menu_advsound`, `menu_automap`, `menu_mapcolors`, `menu_messages`, `menu_scoreboard`, `menu_modreplayer`, `menu_help`, `menu_load`, `menu_save`, `menu_endgame`, `menu_quit`. The commands `menu_resolution_set_custom` and `menu_resolution_commit_changes` are used internally by the video menu. `hiddencompatflags` opens the compatibility flag editor. (?)

### Multiplayer and bots

`addbot`, `removebots`, `listbots`, `pings`, `net_addcontroller`, `net_removecontroller`, `net_listcontrollers`, `say`, `say_team` and `spynext`. These matter only in multiplayer or bot games; speedruns are single player. (?)

### Input actions (`+` and `-`)

These are held-key actions. A bind such as `bind W +forward` starts the action on press and sends the matching `-` command on release.

| Actions | Description |
| --- | --- |
| `+forward`, `+back`, `+moveleft`, `+moveright`, `+left`, `+right` | Move and turn. |
| `+moveup`, `+movedown` | Move up or down while flying or swimming. |
| `+jump`, `+crouch` | Jump and crouch. |
| `+speed`, `+strafe`, `+klook` | Run, keyboard strafe modifier and keyboard look. |
| `+lookup`, `+lookdown`, `+mlook` | Look up and down; mouse look. |
| `+attack`, `+altattack`, `+reload`, `+use`, `+zoom` | Attack, alternate attack, reload (used in this game to change rune), use and zoom. |
| `+user1` to `+user4` | Spare actions for mods and scripts. |
| `+showscores` | Hold to show the scoreboard. |
| `+am_panleft`, `+am_panright`, `+am_panup`, `+am_pandown`, `+am_zoomin`, `+am_zoomout` | Automap panning and zoom. |
