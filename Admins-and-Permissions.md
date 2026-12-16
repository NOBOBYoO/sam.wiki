SAM decides what each player may do from three things: their **role**, their
**permissions**, and their **immunity** and **ban level**. Groups can share the
last three with their members.

## Roles

- **Super Admin:** can do everything, manage every admin and group, and can't be
  banned, kicked or targeted by regular admins. The first one is made by
  [[First Admin Setup]]. SAM always keeps at least one.
- **Admin:** has the permissions, immunity and ban level given to them, plus those
  of their group.
- **Group:** a named set of permissions, levels and immunity that members share.

## Permissions

Each permission unlocks one part of SAM. Super Admins have all of them.

| Permission | Unlocks |
|---|---|
| `addons_monitor` | [[Addons Monitor]]: turning addons on and off, and reloading them. |
| `admins_manager` | [[Admins Manager]]. |
| `settings_manager` | [[Settings Manager]]. |
| `players_manager` | [[Players Manager]]. |
| `kick_players` | Kicking, from the menu and with `!kick`. |
| `rcon_command` | `!rcon`: run server commands and set variables from chat. |
| `admins_chat` | `@` announcements, `@a` admin-only chat, and `@@` center messages: see [[Admins Chat]]. |
| `mute_gag` | [[Mute and Gag]]. |
| `player_reports` | Reviewing reports and `!reports`: see [[Player Reports]]. |
| `teams_manager` | [[Teams Manager]], and `!teams` and `!spec`. |
| `map_manager` | [[Map Manager]] and `!maps`. |
| `bots_manager` | [[Bots Manager]] and `!bots`. |

Two more checks use numbers rather than permissions:

- **Ban level** (0 to 3) decides what the [[Ban Manager]] lets an admin do: level 1
  gives the short bans, level 2 the long ones, and level 3 permanent bans and
  unbanning. A Super Admin counts as level 3.
- **Immunity** (0 to 100) decides who can act on whom. See below.

Reviewing a player report needs `player_reports`, while anyone can *make* a
report with `!report`.

## Immunity

Every admin has an immunity level from 0 to 100. A group's immunity counts too:
an admin gets the higher of their own and their group's.

- You can act on an admin only if your immunity is **higher** than theirs. Equal
  is not enough.
- Super Admins are immune to everyone who isn't a Super Admin.
- Players who are not admins have no immunity, so anyone can act on them.

A blocked action tells you why:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_immune.png" width="451" alt="A player with higher immunity">

Immunity is checked by penalties in the [[Players Manager]] and by bans.

## Ban levels

| Ban level | Ban lengths | Other |
|---|---|---|
| 0 | none | Can't ban. |
| 1 | 5 minutes to 1 day | |
| 2 | 3 days to 1 year | |
| 3 | Permanent | Can unban. |

The profile editor cycles the level from 0 up to the highest you may give. See
[[Ban Manager]] for the lengths in full.

## What a regular admin may change

A regular admin can't manage Super Admins at all. Beyond that:

- **Admins:** they can manage themselves, and any admin with lower immunity.
- **Groups:** any group with lower immunity than their own.
- **Permissions:** they can only switch on permissions they have. Selecting one
  they don't have does nothing.
- **Groups for members:** they can only put admins into a group whose permissions
  and ban level are within their own.
- **Immunity:** the highest they can set is their own minus one.
- **Ban level:** the highest they can set is their own.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_addons_perms.png" width="363" alt="The addon permissions in the profile editor">

## Where to change them

- Super Admins and everyone else: [[Admins Manager]], in the profile editor.
- From the console: `sam_admin_add` and `sam_admin_remove` (see [[Console Commands]]).
- Storage: the admins and groups are kept in `databases/json/` (see
  [[Data and Storage]]).

See also: [[Admin Action Log]] · [[Admins Manager]] · [[First Admin Setup]]
