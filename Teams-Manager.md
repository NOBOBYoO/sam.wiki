Teams Manager moves players between the Terrorists, the Counter-Terrorists and the
Spectators, and moves everyone at once. It's the **Teams Manager** entry under
*Addons* on the home page, and `!teams` opens it from chat.

**Permission:** `teams_manager`. `!spec` moves you to Spectators, and needs the same
permission.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/tm_home.png" width="368" alt="The Teams Manager, with the team counts at the bottom">

## Menu options

| Option | What it does |
|---|---|
| 1. Move To Spectators | Move one player to Spectators. |
| 2. Move To Terrorists | Move one player to the Terrorists. |
| 3. Move To Counter-Terrorists | Move one player to the Counter-Terrorists. |
| 4. Move Everyone To Spectators | Move every player to Spectators. |
| 5. Move Spectators To Teams | Move every spectator into a team. |
| 6. Swap Teams | Swap the two teams. |
| 7. Shuffle Teams | Shuffle the players between the two teams at random. |

The footer shows how many players are in each team.

## Moving a player

Choose the move, then the player.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/tm_pick.png" width="352" alt="Choose a player"><br><sub>Choose a player</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_teams_move.png" width="360" alt="The chat tells everyone"><br><sub>The chat tells everyone</sub></td></tr></table>

## Moving everyone

Options 4 to 7 apply to the whole server at once. Each one tells everyone in the chat
what happened:

- *All players have been moved to Spectators*
- *Teams have been swapped!*
- *Teams have been shuffled!*

## Options you can hide

Each option has its own setting, so you can leave out the ones your server doesn't
need: `enable_move_all_to_spectators_option`, `enable_move_spectators_to_teams_option`,
`enable_swap_teams_option` and `enable_shuffle_teams_option`. The `!teams` and `!spec`
commands have `enable_teams_command` and `enable_spec_command`.

## Commands

| Command | Who | Effect |
|---|---|---|
| `!teams` | `teams_manager` | Opens the menu. |
| `!spec` | `teams_manager` | Moves you to Spectators. |

See also: [[Chat Commands]] · [[Players Manager]] · [[Settings Reference]]
