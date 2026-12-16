The Players Manager holds 19 penalties and fun effects. Use them on one player,
or on a whole team where that makes sense. It's option **1** on the home page,
and every penalty also has its own [chat command](Chat-Commands#players-manager).

**Permission:** `players_manager`. **Kick** also needs `kick_players`.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_menu_1.png" width="250" alt="Page 1"><br><sub>Page 1</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_menu_2.png" width="250" alt="Page 2"><br><sub>Page 2</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_menu_3.png" width="250" alt="Page 3"><br><sub>Page 3</sub></td></tr></table>

## Using a penalty

Pick a penalty, then a player. Penalties with an amount (Slap, Set Cash, Set
Health, Set Armor, Set Speed) ask for it in a third menu.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/flow_slap.png" width="880" alt=""></p>

After a one-shot penalty like **Kill** you're back on the player list, ready for
the next player. Amount menus stay open after each choice, so you can slap
someone again, or give the next amount, without starting over.

The player list ends with a reminder of the chat command for the penalty:

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_choose_kick.png" width="360" alt="Choosing a player to kick"><br><sub>Choosing a player to kick</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_choose_setcash.png" width="360" alt="Teams come first for Set Cash"><br><sub>Teams come first for Set Cash</sub></td></tr></table>

### Whole teams

**Respawn**, **Set Cash**, **Set Health**, **Set Armor** and **Set Speed** also
work on groups of players. In the menu, three extra options sit above the player
names: *To all Players*, *Counter-Terrorist Team* and *Terrorist Team*. The chat
commands take any [player filter](Chat-Commands): `!setcash #ct 16000`,
`!respawn #dead`, `!setspeed #all 1.5`.

### Amounts

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_setcash_amount.png" width="352" alt="Set Cash"><br><sub>Set Cash</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_sethp_amount.png" width="352" alt="Set Health"><br><sub>Set Health</sub></td></tr></table>
<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_setarmor_amount.png" width="352" alt="Set Armor"><br><sub>Set Armor</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pm_setspeed_amount.png" width="360" alt="Set Speed"><br><sub>Set Speed</sub></td></tr></table>

| Penalty | Choices in the menu | Chat command range |
|---|---|---|
| Slap | No Damage, then 5 to 100 in steps of 5 | 0 to 100, rounded to 5 |
| Set Cash | Remove Cash, then 800 to 16000 in steps of 800 | any amount |
| Set Health | 1, then 5 to 100 in steps of 5 | any amount |
| Set Armor | Remove Armor, 25, 50, 75, 100 | 0 to 100 |
| Set Speed | 0.25x, 0.5x, 0.75x, Normal, 1.25x, 1.5x, 2.0x | 0.25 to 2.0 in steps of 0.25 |

## The penalties

| # | Penalty | Command | What happens |
|---|---|---|---|
| 1 | Kick | `!kick` | Kicks the player, with an optional reason. The kick is saved in the player's profile. |
| 2 | Kill | `!kill` | Kills the player. |
| 3 | Slap | `!slap` | Deals damage and pushes the player in a random direction, with a slap sound. |
| 4 | Respawn | `!respawn` | Brings the player (or team) back to life where they spawn. |
| 5 | Strip Weapon | `!strip` | Makes the player drop the weapon in their hands (not the knife). |
| 6 | Freeze / Unfreeze | `!freeze` | Freezes the player in place; again to unfreeze. |
| 7 | Set NoClip Mode | `!noclip` | Toggles flying through walls. |
| 8 | Set God Mode | `!godmode` | Toggles taking no damage. |
| 9 | Set Jetpack Mode | `!jetpack` | Toggles a jetpack (hold jump to fly). |
| 10 | Set Blind Mode | `!blind` | Toggles a white screen that blinds the player. |
| 11 | Set Drugs Effect | `!drugs` | Toggles a swaying, color-shifting view. |
| 12 | Set Cash | `!setcash` | Sets the cash of the player or team. |
| 13 | Set Health | `!sethp` | Sets the health of alive players. |
| 14 | Set As Firework | `!firework` | Launches the player into the air with a shake and beeps, then explodes them. |
| 15 | Set On Fire | `!burn` | Sets the player on fire. |
| 16 | Set Armor | `!setarmor` | Sets the armor of the player or team. |
| 17 | Set Speed | `!setspeed` | Changes how fast the player or team moves. |
| 18 | Beacon | `!beacon` | Toggles a ring and a beep around the player, so everyone can find them. |
| 19 | Time Bomb | `!timebomb` | Starts a 5-second countdown, then the player explodes. Again to defuse. |

Effects like freeze, noclip, god mode, jetpack, blind, drugs, beacon and time bomb
end when the player dies or the map changes. Fire also ends on death.

Every penalty is announced in the chat:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_slap.png" width="452" alt="A slap in the chat">

## Immunity

Penalties for a single player respect [immunity](Admins-and-Permissions#immunity).
You can't use them on an admin whose immunity is equal to or higher than yours,
or on a Super Admin. You *can* always use them on yourself.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_immune.png" width="451" alt="Action denied">

Team penalties (Respawn, Set Cash and the other amounts) apply to everyone on the
team.

## Settings

Each chat command can be turned off on its own, with the
`enable_!<command>_command` settings: `enable_!slap_command`,
`enable_!timebomb_command` and so on. The menu options stay available. See
[Settings Reference](Settings-Reference#players-manager).

Every penalty is recorded in the [[Admin Action Log]], with the amount for Slap,
Set Cash, Set Health, Set Armor and Set Speed.
