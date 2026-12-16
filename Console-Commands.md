SAM's console commands run from the server console, or over RCON. They do what the menus do, for when you'd rather type: a quick ban, a list of the admins, or a script. Type `sam_help` at any time to see the list.

```
sam_help
```

## Commands

| Command | Arguments | What it does |
|---|---|---|
| `sam_help` | | Lists the SAM console commands. |
| `sam_admins` | | Lists the admins, with their group and whether they're online. |
| `sam_admin_add` | `<steamid/player> [super]` | Adds an admin. Add `super` to make a Super Admin. |
| `sam_admin_remove` | `<steamid/player>` | Removes an admin. |
| `sam_addon` | `<list/enable/disable/reload> [addon]` | Lists, enables, disables or reloads an addon. |
| `sam_ban` | `<steamid/player> <minutes, 0 = permanent> [reason]` | Bans a player. |
| `sam_unban` | `<steamid>` | Lifts a ban. Takes a SteamID. |
| `sam_bans` | | Lists the active bans. |
| `sam_mute` | `<steamid/player> <minutes/map/perm> [reason]` | Mutes a player. |
| `sam_unmute` | `<steamid/player>` | Unmutes a player. |
| `sam_gag` | `<steamid/player> <minutes/map/perm> [reason]` | Gags a player. |
| `sam_ungag` | `<steamid/player>` | Ungags a player. |
| `sam_silence` | `<steamid/player> <minutes/map/perm> [reason]` | Mutes and gags a player. |
| `sam_unsilence` | `<steamid/player>` | Lifts a silence. |
| `sam_kick` | `<player> [reason]` | Kicks a player. |
| `sam_reports` | | Lists the open player reports. |

For mutes, gags and silences, the length is in minutes, `map` (until the map changes) or `perm`. For `sam_ban`, `0` means permanent.

## Players and SteamIDs

Give a player by name, or by part of a name when only one player matches. If more than one player matches, SAM lists the matches and does nothing.

A player who isn't on the server needs their SteamID, in the `[U:1:N]` form, such as `[U:1:1003]`. Don't use the older `STEAM_0:` form: SAM doesn't convert it yet, so the command can't find the player.

## Examples

```
sam_admins
sam_admin_add [U:1:1006]
sam_admin_add Eve super
sam_admin_remove Eve
sam_mute Charlie 30 Mic spam
sam_gag Dave perm
sam_unmute Charlie
sam_ban [U:1:1007] 0 Wallhack
sam_bans
sam_unban [U:1:1007]
sam_kick Bob Spamming
sam_reports
sam_addon list
sam_addon disable map_manager
sam_addon enable map_manager
sam_addon reload ban_manager
```

Each action prints a line to the console. These are the replies from a test server:

| Command | Reply |
|---|---|
| `sam_mute Charlie 30 Mic spam` | `Charlie is now muted` |
| `sam_unmute Charlie` | `Charlie is no longer muted` |
| `sam_gag Dave perm` | `Dave is now gagged` |
| `sam_admin_add Eve` | `Eve ([U:1:1006]) is now an Admin` |
| `sam_admin_remove Eve` | `Eve ([U:1:1006]) is no longer an admin` |
| `sam_kick Bob Spamming` | `Bob has left the server (Spamming)`, then `Bob has been kicked` |
| `sam_addon disable map_manager` | `Map Manager: Disabled` |
| `sam_addon enable map_manager` | `Map Manager: Enabled` |
| `sam_addon reload ban_manager` | `Ban Manager: Reloaded` |

The listing commands print a short report:

```
SAM admins (2):
  [U:1:1001] Admin [Super Admin] - Online
  [U:1:1002] Alice (Moderators) - Online
```

```
Active bans (2):
  [U:1:1007] Mallory - Permanent, by Server (Reason: Wallhack)
  [U:1:1008] Trent - 02/05/2026 at 21:37:00, by Server (Reason: Team killing)
```

```
Open player reports (2):
  #1 01/05/2026 at 21:37:00: Dave ([U:1:1005]) by Charlie - Cheating
  #2 01/05/2026 at 21:37:01: Bob ([U:1:1003]) by Eve - Mic spam
```

`sam_addon list` shows each addon with its state. This is from a test server:

```
  admins_chat (Admins Chat) - Enabled
  ban_manager (Ban Manager) - Enabled
  bomb_countdown (Bomb Countdown) - Enabled
  bots_manager (Bots Manager) - Enabled
  damage_display (Damage Display) - Enabled
  example_addon (Example Addon) - Disabled
  high_ping_kicker (High Ping Kicker) - Enabled
  join_leave_messages (Join Leave Messages) - Enabled
  map_manager (Map Manager) - Enabled
  mute_gag (Mute & Gag) - Enabled
  no_collision (No Collision) - Enabled
  player_reports (Player Reports) - Enabled
  server_rules (Server Rules) - Enabled
  teams_manager (Teams Manager) - Enabled
```

## Errors

| Message | Meaning |
|---|---|
| `No player found matching "Bob"` | No player on the server matches. For a player who has left, use their SteamID. |
| `<N> players match "<text>": <names>` | More than one player matches. Use a longer part of the name, or the SteamID. |
| `Usage: sam_unban <steamid> (of a banned player)` | `sam_unban` needs the SteamID of a banned player. |
| `Usage: sam_kick <player> [reason]` | The player is missing. |

## The client command

`sam_menu` is a client command. Typed in the game console, it opens SAM's home page for an admin. If there are no admins yet, it starts the [[First Admin Setup]] instead.

You can bind it to a key, so the menu is one key away:

```
bind "F5" "sam_menu"
```

See also: [[Chat Commands]] · [[Ban Manager]] · [[Mute and Gag]] · [[Addons Monitor]]
