Bots Manager adds and removes bots, and changes the bot settings that the server
uses for them, from the menu or with `!bots`. It's the **Bots Manager** entry under
*Addons* on the home page.

**Permission:** `bots_manager`.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bots_home.png" width="387" alt="The Bots Manager">

## Adding and removing bots

| Option | What it does |
|---|---|
| 1. Add a Bot | Add a bot, with the game choosing its team. |
| 2. Add a Bot to Counter-Terrorists | Add a bot to the Counter-Terrorists. |
| 3. Add a Bot to Terrorists | Add a bot to the Terrorists. |
| 4. Remove a Bot | Remove one bot. |
| 5. Remove all Bots | Remove every bot. |

## Bot settings

**6. Bots Settings** holds the bot server variables, in three pages. Each entry
shows its current value. Selecting one changes it.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bots_settings_1.png" width="360" alt="Page 1: quota, mode, difficulty, chatter"><br><sub>Page 1: quota, mode, difficulty, chatter</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bots_settings_2.png" width="360" alt="Page 2: following and walking"><br><sub>Page 2: following and walking</sub></td></tr></table>

The first page has the bot quota, the quota mode, difficulty, chatter, defer to human,
join after player and randombuy. The second page has the commands auto follow, stop, auto vocate, walk, flipout, don't
shoot and zombie, and the third page the weapons bots may use: grenades, machine guns,
snipers, pistols, rifles, rogues and sub machine guns.

**Quota** is the number of bots to keep on the server. Its list runs over five pages, from 0 upwards.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bots_quota.png" width="352" alt="Choosing the bot quota">

Some of these commands are `sv_cheats` protected. The menu says so at the bottom of
the page. Turn `sv_cheats` on to change them, and turn it off again afterwards.

The settings are saved when the addon unloads, so the server remembers them the next
time SAM loads.

## Commands and console

| Command | Who | Effect |
|---|---|---|
| `!bots` | `bots_manager` | Opens the menu. |

The bot variables are ordinary server variables (`bot_*`), so they can also be set
with `!rcon` (see [[Chat Commands]]).

See also: [[Chat Commands]] · [[Admins and Permissions]] · [[Other Addons]]
