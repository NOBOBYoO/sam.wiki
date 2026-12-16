Chat commands are typed in the game chat. Every command also works with the
`!sam_` prefix, for servers where another plugin already uses the short name:
`!kick` and `!sam_kick` are the same command.

Commands that take a player accept part of a name: `!slap bo` finds **Bob**. If
several players match, SAM lists them and asks for more of the name. Commands
marked with a *player filter* also take a whole group:

| Filter | Players |
|---|---|
| `#all` | Everyone |
| `#human` | Every human player |
| `#ct` / `#t` / `#spec` | Counter-Terrorists / Terrorists / Spectators |
| `#alive` / `#dead` | Alive / dead players |
| `#bot` | Bots |

Run a command without arguments to open its menu instead.

## Core

| Command | Who | Description |
|---|---|---|
| `!sam` | Admins | Open SAM's home page. Starts the [[First Admin Setup]] while there are no admins. |
| `!admins` | Everyone | The admins online right now, with their groups. |
| `!rcon <command or variable> [value]` | `rcon_command` permission | Run a server command or set a server variable. |

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/admins_online.png" width="352" alt="!admins">

### `!rcon`

```
!rcon mp_timelimit 45          set a server variable
!rcon mp_restartgame 1         run a command with arguments
!rcon bot_kick                 commands without arguments: only bot_ and es_ commands
!rcon sv_gravity 400; mp_friendlyfire 1     several commands (Super Admins only)
```

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_rcon.png" width="373" alt="!rcon in the chat">

- Setting `sv_cheats` or `rcon_password` needs a **Super Admin**.
- Running several commands at once (with `;`) needs a **Super Admin**.
- A command without arguments is only allowed for `bot_` and `es_` commands.
- Every `!rcon` is recorded in the [[Admin Action Log]].
- Turn the command off with the `enable_!rcon_command` setting.

## Players Manager

All need the `players_manager` permission (and `kick_players` for `!kick`).
Immunity applies: you can't use them on an admin with equal or higher immunity.
See [[Players Manager]].

| Command | Arguments | Effect |
|---|---|---|
| `!kick` | `<player> [reason]` | Kick the player, with an optional reason. |
| `!kill` | `<player>` | Kill the player. |
| `!slap` | `<player> [damage]` | Slap: a push and 0 to 100 damage (rounded to 5). |
| `!respawn` | `<player or filter>` | Bring dead players back to life. |
| `!strip` | `<player>` | Remove the player's weapons. |
| `!freeze` | `<player>` | Freeze, or unfreeze. |
| `!noclip` | `<player>` | Toggle NoClip (fly through walls). |
| `!godmode` | `<player>` | Toggle God Mode. |
| `!jetpack` | `<player>` | Toggle Jetpack mode. |
| `!blind` | `<player>` | Toggle a blinding screen. |
| `!drugs` | `<player>` | Toggle the drugs effect. |
| `!setcash` | `<player or filter> <amount>` | Set the cash. |
| `!sethp` | `<player or filter> <amount>` | Set the health (alive players). |
| `!setarmor` | `<player or filter> <amount>` | Set the armor (0 to 100). |
| `!setspeed` | `<player or filter> <multiplier>` | Speed from 0.25 to 2.0 (1.0 is normal), in steps of 0.25. |
| `!firework` | `<player>` | Launch the player into the air, then explode. |
| `!burn` | `<player>` | Set the player on fire. |
| `!beacon` | `<player>` | Toggle a beacon: a ring and a sound around the player. |
| `!timebomb` | `<player>` | Start a 5-second time bomb; again to defuse it. |

```
!kick Bob Spamming the mic
!slap Bob 10
!setcash #ct 16000
!setspeed Alice 1.5
!respawn #dead
```

Without an amount, `!setcash`, `!sethp`, `!setarmor` and `!setspeed` open the
amount menu for that player. Each command can be turned off in the
[settings](Settings-Reference#players-manager).

## Mute & Gag

Need the `mute_gag` permission. See [[Mute and Gag]].

| Command | Arguments | Effect |
|---|---|---|
| `!mute` | `<player> [length] [reason]` | Mute the player's voice. |
| `!gag` | `<player> [length] [reason]` | Block the player's chat. |
| `!silence` | `<player> [length] [reason]` | Both. |
| `!unmute` / `!ungag` / `!unsilence` | `<player>` | Lift it. |

The length is a number of **minutes**, **`map`** (until the map changes) or
**`perm`** (permanent). Without a length, a menu asks for it. The player can be a
name, or a SteamID for an offline player.

```
!mute Charlie 30 Mic spam
!gag Dave map
!silence [U:1:24691] perm Harassment
!unmute Charlie
```

## Player Reports

| Command | Who | Effect |
|---|---|---|
| `!report` | Everyone | Choose a player and a reason from menus. |
| `!report <player> [reason]` | Everyone | Report directly; without a reason, a menu asks for it. |
| `!reports` | `player_reports` permission | Review the reports. |

See [[Player Reports]].

## Other addons

| Command | Who | Addon |
|---|---|---|
| `!rules` | Everyone | [[Server Rules]]: show the rules. |
| `!teams` | `teams_manager` permission | [[Teams Manager]] menu. |
| `!spec` | `teams_manager` permission | Move yourself to Spectators. |
| `!maps` | `map_manager` permission | [[Map Manager]] menu. |
| `!bots` | `bots_manager` permission | [[Bots Manager]] menu. |

[[Admins Chat]] adds chat prefixes rather than commands: `@text` announces to the
server, `@a text` writes to the online admins only, and `@@text` shows a message
in the center of everyone's screen.

## Errors you may see

| Message | Meaning |
|---|---|
| *Commands System: This command is disabled!* | The command is turned off in the settings. |
| *Commands System: You do not have permission to use this command!* | You're missing the permission it needs. |
| *2 players match "bo": Bob, Bobby* | Type more of the name. |
| *Target is not a valid player or player filter.* | No player matches. |
| *This command does not accept multiple targets* | That command only takes one player, not a filter. |

See also: [[Console Commands]] · [[The Menu System]]
