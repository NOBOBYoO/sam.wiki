Mute & Gag stops a player from being heard or from writing in the chat. **Mute**
blocks voice, **gag** blocks text, and **silence** does both. Each can last until
the map changes, for a set number of minutes, or permanently. It's option **6** on
the home page.

**Permission:** `mute_gag`. Every penalty is kept by SteamID, so it stays with the
player when they reconnect, and it survives a map change unless it was set *until
map change*.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/mg_home.png" width="356" alt="Mute &amp; Gag">

## Menu options

| Option | What it does |
|---|---|
| 1. Mute a Player (Voice) | Mute a player's voice. |
| 2. Gag a Player (Chat) | Stop a player's chat messages. |
| 3. Silence a Player (Both) | Mute and gag together. |
| 4. Muted & Gagged Players | The penalties in place. Select one to see or remove it. |

## Choosing a player

Pick the player from the list, online first, then offline (from the player
profiles, so you can penalise someone who has left).

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/mg_player_list.png" width="352" alt="Choose a player to mute: online first, then offline">

## Choosing a length

Then choose how long. The lengths are the same for all three penalties.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/mg_length.png" width="352" alt="The lengths: until map change, 5 minutes up to permanent">

| Length | Ends |
|---|---|
| Until Map Change | When the map changes. |
| 5 Minutes, 30 Minutes, 1 Hour, 1 Day, 1 Week | After that time. |
| Permanent | Never, until removed. |

## What the player sees

The player is told in a hint at the bottom of the screen, and everyone is told in the
chat, unless `announce_penalties` is off (then only the admins see it, and the player still gets the hint).

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_example.png" width="360" alt="The player is told"><br><sub>The player is told</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_mute.png" width="360" alt="Everyone is told in the chat"><br><sub>Everyone is told in the chat</sub></td></tr></table>

A gagged player who tries to talk sees *You are gagged! Until Map Change*, and their
message is not sent. Gagged players can still use chat commands such as `!rules`,
unless `gagged_can_use_commands` is turned off.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_gagged.png" width="415" alt="A gagged player who tries to chat">

## Muted & Gagged Players

This list shows every active penalty. Select a player to open their profile, which
has the penalty, the admin who gave it, the expiry, the reason, and a **Remove** option.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/mg_penalized_list.png" width="352" alt="The list of penalties"><br><sub>The list of penalties</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/mg_profile.png" width="360" alt="A penalty's profile"><br><sub>A penalty's profile</sub></td></tr></table>

Removing a penalty is announced in the chat, the same as giving one.

## Commands

| Command | Effect |
|---|---|
| `!mute <player> [length] [reason]` | Mute. |
| `!gag <player> [length] [reason]` | Gag. |
| `!silence <player> [length] [reason]` | Both. |
| `!unmute`, `!ungag`, `!unsilence` | Lift it. |

The length is minutes, `map` (until the map changes) or `perm`. Leave it out to get
the length menu. The player can be a name, or a SteamID for an offline player. See
[[Chat Commands]].

The console versions are `sam_mute`, `sam_gag`, `sam_silence` and their `sam_un...`
partners, which take a SteamID or a name (see [[Console Commands]]).

## Settings

| Setting | Default | What it does |
|---|---|---|
| `enable_commands` | Enabled | Turns the `!mute` family of commands on and off. |
| `gagged_can_use_commands` | Enabled | Lets gagged players still use chat commands. |
| `announce_penalties` | Enabled | Tells everyone in the chat when a player is penalised. |
| `addon_name_in_notifications` | Enabled | Puts *MUTE & GAG* in front of the announcements. |

Every setting is in the [[Settings Reference]].

See also: [[Ban Manager]] · [[Players Manager]] · [[Admins and Permissions]]
