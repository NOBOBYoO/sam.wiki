The Admin Action Log is a record of what admins do with SAM: who kicked whom, who changed a setting, who added an admin, and so on. Super Admins read it from option **7** of the [[Admins Manager]].

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_actions_log.png" width="358" alt="The log, newest first">

## Reading the list

Each line is one action, with its date. In this example, `Admin` is the name of the admin who did it:

```
01/05 Admin: Kick > Dave
01/05 Admin: Setting
01/05 Admin: Freeze / Unfreeze > Charlie
01/05 Admin: RCON
01/05 Admin: Set Cash > #ct
01/05 Admin: Slap > Bob
01/05 Server: Gag > Dave
```

The name before the colon is who did it. `Server` means no admin was involved: the action came from the server console, such as a `sam_ban` or `sam_kick`. The text after the arrow is the target: a player, or a group such as `#ct`.

Select an action to see its details:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_actions_log_entry.png" width="353" alt="One entry: the action, the admin, the target and the details">

Each entry shows:

- **Action:** what was done.
- **Date:** when it happened.
- **Admin:** the admin's name and SteamID.
- **Target:** the player, with their SteamID.
- **Details:** the reason, the length, the value set, or the command run. For a kick, the details are the reason.

## What is recorded

| Kind | Actions |
|---|---|
| Players | The Players Manager penalties, under their menu names, such as *Slap*, *Set Cash* and *Freeze / Unfreeze*. Kicks. |
| Bans | *Ban* and *Unban*. |
| Mutes and gags | Mutes, gags and silences, and their removals. |
| Admins and groups | *Add Admin* and *Remove Admin*, and the changes made in the Admins Manager. |
| Addons | *Enable Addon*, *Disable Addon*, *Reload Addon*, *Lock Addon* and *Unlock Addon*. |
| Settings | *Setting*, with the section, key and new value. |
| Maps | *Change Map*, *Next Map*, *Blacklist Map* and *Unblacklist Map*. |
| Teams | *Move Player*. |
| RCON | *RCON*, with the command in the details. |
| Reports | Changes made to player reports. |

The list shows the latest 70 entries, newest first.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `log_admin_actions` | Enabled | Turns recording on or off. |
| `admin_actions_log_days` | 90 | Days to keep an entry. `0` keeps them forever. |

When logging is off, the log still opens, and its footer says *Logging is disabled in the settings*. Old entries are removed once they're older than `admin_actions_log_days`.

## Who can read it

Only Super Admins. A regular admin who opens the Admins Manager sees option 7 blocked (see [[Admins Manager]]).

## Storage

The log is kept in the SQLite database `databases/sql/admin_actions.db`. See [[Data and Storage]].

See also: [[Admins Manager]] · [[Settings Reference]] · [[Admins and Permissions]]
