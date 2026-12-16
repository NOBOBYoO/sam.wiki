Map Manager changes the map now (after a short countdown) or at the end of the round,
sets the next map, runs a rotation through the maps, and blacklists maps you don't
want used. It's the **Map Manager** entry under *Addons* on the home page, and `!maps`
opens it from chat.

**Permission:** `map_manager`.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/mm_home.png" width="352" alt="The Map Manager: the current and the next map">

## Menu options

| Option | What it does |
|---|---|
| 1. Change Map Immediately | Pick a map. The change happens after a 5-second countdown. |
| 2. Change Map At Round End | Pick a map. It changes when the round ends. |
| 3. Set Next Map | Pick the map to play after the current one. |
| 4. Map Rotation | Turn the automatic rotation on or off. |
| 5. Manage Blacklist | Choose the maps that are never used. |

The footer shows the current map and the next map (or *None*).

## Choosing a map

The list shows the maps on the server's map list. The current map is marked
*(Current Map)*.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/mm_selection.png" width="352" alt="Change Map Immediately: pick a map">

Everyone is told what's happening in the chat, for example:

- *Changing map to cs_office in 5 seconds...*
- *Map change to de_inferno scheduled at round end.*
- *Next map set to de_nuke.*

## Rotation

With **Map Rotation** on, SAM cycles through every map that isn't blacklisted, in a
random order, with no repeats until all have been played.

`notify_next_map_at_game_end` (on by default) tells every player the next map when
the game ends and the map is about to change.

## The blacklist

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/mm_blacklist.png" width="536" alt="The blacklist: each map has a box">

Select a map to add it to the blacklist, or take it off. Blacklisted maps are left out
of manual changes and of the rotation. Use it for maps that don't suit your players,
or that aren't working on your server.

## Commands and console

| Command | Who | Effect |
|---|---|---|
| `!maps` | `map_manager` | Opens the menu. |

Map changes made in the menu are recorded in the [[Admin Action Log]] (*Change Map*,
*Next Map*, *Blacklist Map*).

See also: [[Chat Commands]] · [[Settings Reference]] · [[Admins and Permissions]]
