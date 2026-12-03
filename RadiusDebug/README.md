# RadiusDebug (hitbox viewer) for Hell Worlds Reinvigorated

File: `MWR_RadiusDebug_Player.pk3`

Draws a wireframe box around actors using their radius and height. It does not draw walls or map geometry.

## Load it

Put the `.pk3` next to `LaunchHellWorlds.exe` and start the game with:

```
.\LaunchHellWorlds.exe -file .\MWR_RadiusDebug_Player.pk3
```

Use only one RadiusDebug mod at a time. Hardware rendering is required (`vid_rendermode 4`, the default here).

## Use it

Open **Options → Radius Debug Options**.

- **Presets**: All Actors, Only Monsters, Only Shootables, Only Solids, Only Pickups, Only Non-Solids, Only Non-BlockMap, Nothing.
- **Show Player Box**: separate on/off switch for your own box. Console: `radiusdebug_Player 1` / `radiusdebug_Player 0`.
- **Print List**: prints the tracked actors, sorted by distance to you.

Box colors: red = live monster, yellow = shootable (this includes you), green = solid, cyan = pickup, magenta = non-solid, white = not on the blockmap.

"All Actors" can cost a lot of FPS on this game, because it spawns many actors. Prefer a narrower preset, for example "Only Monsters" or "Only Solids".

## What was changed from the original

Based on the MWR version of RadiusDebug found on the ZDoom forum thread
["RadiusDebug – Actor radius (hitbox) tool"](https://forum.zdoom.org/viewtopic.php?t=60804).

- Added the `radiusdebug_Player` option and menu entry. The player's box is no longer controlled by the exclude lists or the presets.
- Removed `PlayerPawn` from the default exclude lists.

This modified build has not been tested by its author in a full run. Please open an issue if something breaks.

## Credits and license

RadiusDebug is by **Nash Muhandes** (2018–2021). The MWR edition used here carries a 2022 copyright of **Mike Ratzlaff**. The forum thread also credits **Sir Robin** for later reworked versions with colors, class lists and a menu; I have not verified exactly whose code is in this build. It is released under the **MIT License**; the full text is in `LICENSE.txt` inside the `.pk3`. This repository is not affiliated with them or with the game's developers.

## Not tested

The modified build was prepared without running it in GZDoom; it has been tried only in a few play sessions. Please report problems as an issue.
