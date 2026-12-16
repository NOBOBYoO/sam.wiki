SAM keeps its information in two places: plain text files you can edit, and files SAM writes itself. Knowing where each thing lives helps with backups, moving to a new server, and fixing problems by hand.

## Folders

| Folder | Holds |
|---|---|
| `settings/` | The settings file, and the text files you can edit. |
| `databases/json/` | Admins, groups, player profiles, addons, bans, mutes, reports, the map blacklist and the bot settings. |
| `databases/sql/` | The admin action log and the ban history. |
| `addons/` | The addons, each in its own folder. |

## Files you can edit

| File | What it controls |
|---|---|
| `settings/settings.json` | Every setting. See [[Settings Reference]]. |
| `settings/ban_reasons.txt` | The reasons offered when banning a player. |
| `settings/report_reasons.txt` | The reasons offered when reporting a player. It's created with the defaults the first time the Player Reports addon loads. |
| `settings/server_rules.txt` | The rules shown by `!rules`. The file is read each time the rules are shown, so changes apply straight away. |
| `settings/info_window.txt` | The text of the info window. |

## Databases

SAM writes these itself. Don't edit them while the server is running.

| File | Holds |
|---|---|
| `databases/json/admins_database.json` | The admins, with their group, levels and permissions. |
| `databases/json/groups_database.json` | The admin groups. |
| `databases/json/players_profile_database.json` | Player profiles, including their kick history. |
| `databases/json/addons.json` | Each addon's state (enabled or disabled) and lock. |
| `databases/json/banned_players_database.json` | The active bans. |
| `databases/json/mute_gag_database.json` | The active mutes and gags. |
| `databases/json/player_reports_database.json` | The player reports. |
| `databases/json/map_manager_blacklist.json` | The blacklisted maps. |
| `databases/json/bots_manager.json` | The bot settings. SAM saves them when the Bots Manager unloads. |
| `databases/sql/admin_actions.db` | The [[Admin Action Log]]. |
| `databases/sql/sam.db` | The ban history, by year and month. |

The SQLite databases are standard SQLite files, which any SQLite viewer can open.

## Backups

Copy `settings/` and `databases/` with the server stopped, so SAM isn't writing a file while you copy it. To move to a new server, copy the same folders to the same place in the new install.

## Old ban logs

Earlier versions kept the ban history in `ban_logs.json`. The first time this version runs, that history is moved into `sam.db`, and the old file is renamed to `ban_logs.json.migrated`. Keep it as a backup, or delete it once you're happy.

See also: [[Installation]] · [[Settings Reference]] · [[FAQ and Troubleshooting]]
