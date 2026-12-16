# Settings Reference

Every setting SAM has, with the value it ships with. The defaults below are the
values a fresh install starts from.

- **In the game:** the [[Settings Manager]] turns on/off settings on and off. A
  click on a setting flips it, and every change is recorded in the
  [[Admin Action Log]]. Its help window lists every setting of a section with
  its current value.
- **In the file:** numbers, text and lists (such as the chat prefix or the ban
  length) are not in the menu. Change them in `settings/settings.json`, while the
  server is stopped, so SAM does not overwrite your change when it saves.

Each module's settings are under the module's name. The key in backticks is the
name used in `settings.json`.


## General

| Setting | Default | What it does |
|---|---|---|
| Admin Actions Log Days<br>`admin_actions_log_days` | `90` | Days the Admin Actions Log entries are kept (0 = forever). |
| Anti Spam Chat Messages<br>`anti_spam_chat_messages` | `Disabled` | Enable blocking of repetitive messages sent by SAM for a few seconds. |
| Chat Prefix<br>`chat_prefix` | `{red}SAM` | Prefix displayed at the beginning of every chat message. Can include color coding. Example: {red}SAM If set to False, then no prefix will be displayed. |
| Disable Server Autokick<br>`disable_server_autokick` | `Enabled` | Disables the server autokick feature to prevent players from being kick for idle/team-killing players (Recommended) |
| Enable !Admins Command<br>`enable_!admins_command` | `Enabled` | Enable the !admins command to display a list of online admins. |
| Enable !Rcon Command<br>`enable_!rcon_command` | `Enabled` | Enable the !rcon command for admins to execute server commands via chat. |
| Enable Menus Clock<br>`enable_menus_clock` | `Enabled` | Display a clock in the top-right corner of all menus. |
| Log Admin Actions<br>`log_admin_actions` | `Enabled` | Record admin actions (kicks, bans, penalties, mutes, rcon, admin/setting changes...) in the Admin Actions Log, viewable by Super Admins in the Admins Manager. |
| Menus Separator Line Length<br>`menus_separator_line_length` | `35` | Specify the length of separator lines in menus (Max: 50). |

## Admins Chat

| Setting | Default | What it does |
|---|---|---|
| Allow Custom Chat Colors<br>`allow_custom_chat_colors` | `None` | Allow color codes such as {red} in text the admin types. SAM name and tag colors are not affected. |
| Announce Anonymous<br>`announce_anonymous` | `None` | Announcements show as SERVER with no admin name. If disabled, the admin name is included. |
| Enable Admin Channel<br>`enable_admin_channel` | `None` | Allow @a (or @admin) in chat to message online admins only. |
| Enable Announce<br>`enable_announce` | `None` | Allow @ in chat to announce to the whole server. Requires the Admins Chat permission. Super Admins always can. |
| Enable Center<br>`enable_center` | `None` | Allow @@ in chat to show a center-screen message to everyone. Requires the Admins Chat permission. Super Admins always can. |
| Format Admin Chat<br>`format_admin_chat` | `None` | Reprint admin chat with team colors, dead/spec tags, and group names. |
| Hide Admin Group<br>`hide_admin_group` | `None` | Hide the admin group name on formatted public and team chat. |

## Ban Manager

| Setting | Default | What it does |
|---|---|---|
| Sync Engine Bans<br>`sync_engine_bans` | `None` | Also add SAM's bans to the server's own ban list (banid/writeid, saved in cfg/banned_user.cfg), and remove them when unbanned. Bans then also hold while SAM is not loaded. |

## High Ping Kicker

| Setting | Default | What it does |
|---|---|---|
| Ban Length<br>`ban_length` | `None` | The length of the ban, in minutes |
| Exempt Admins<br>`exempt_admins` | `None` | Admins are never warned or kicked for high ping |
| Maximum Warnings<br>`maximum_warnings` | `None` | The maximum number of warnings before the player is kicked |
| Minimum Ping Limit<br>`minimum_ping_limit` | `None` | The minimum ping before the player starts being warned |
| Warning Interval<br>`warning_interval` | `None` | The interval, in seconds, between warnings sent to players |

## Map Manager

| Setting | Default | What it does |
|---|---|---|
| Map Rotation Enabled<br>`map_rotation_enabled` | `None` | If enabled, the server will automatically cycle through all eligible maps (non-blacklisted) using a simple rotation pool. |
| Notify Next Map At Game End<br>`notify_next_map_at_game_end` | `None` | If enabled, all players are notified of the next map when the game ends and the map is about to change. |

## Mute & Gag

| Setting | Default | What it does |
|---|---|---|
| Addon Name In Notifications<br>`addon_name_in_notifications` | `None` | Enables the addon name in notifications. |
| Announce Penalties<br>`announce_penalties` | `None` | Tell everyone in the chat when a player is muted or gagged. If disabled, only the admins and the player are told. |
| Enable Commands<br>`enable_commands` | `None` | Enables the !mute, !unmute, !gag, !ungag, !silence and !unsilence commands. |
| Gagged Can Use Commands<br>`gagged_can_use_commands` | `None` | Gagged players can still use chat commands (e.g. !rules). |

## Player Reports

| Setting | Default | What it does |
|---|---|---|
| Enable Report Command<br>`enable_report_command` | `None` | Enables the !report command, for every player. |
| Notify Admins On Join<br>`notify_admins_on_join` | `None` | Tell admins about the open reports when they join the server. |
| Notify Reporter<br>`notify_reporter` | `None` | Tell the reporter (if online) when their report is reviewed. |
| Report Cooldown<br>`report_cooldown` | `None` | Seconds a player must wait between two reports. |
| Reports History Size<br>`reports_history_size` | `None` | How many reviewed reports are kept (open reports are always kept). |

## Players Manager

| Setting | Default | What it does |
|---|---|---|
| Enable !Beacon Command<br>`enable_!beacon_command` | `None` | Enable the !Beacon command Makes the player visible with a beacon effect |
| Enable !Blind Command<br>`enable_!blind_command` | `None` | Enable the !Set Blind Mode command Applies a visual impairment effect to the player |
| Enable !Burn Command<br>`enable_!burn_command` | `None` | Enable the !Set On Fire command Sets the player on fire |
| Enable !Drugs Command<br>`enable_!drugs_command` | `None` | Enable the !Set Drugs Effect command Applies a drugs effect to the player |
| Enable !Firework Command<br>`enable_!firework_command` | `None` | Enable the !Set As Firework command Transforms the player into a firework |
| Enable !Freeze Command<br>`enable_!freeze_command` | `None` | Enable the !Freeze / Unfreeze command Freezes or unfreezes the player |
| Enable !Godmode Command<br>`enable_!godmode_command` | `None` | Enable the !Set God Mode command Enables or disables God Mode for the player |
| Enable !Jetpack Command<br>`enable_!jetpack_command` | `None` | Enable the !Set Jetpack Mode command Grants or removes a jetpack for the player |
| Enable !Kick Command<br>`enable_!kick_command` | `None` | Enable the !Kick command Kicks the player from the server |
| Enable !Kill Command<br>`enable_!kill_command` | `None` | Enable the !Kill command Instantly eliminates the player |
| Enable !Noclip Command<br>`enable_!noclip_command` | `None` | Enable the !Set NoClip Mode command Grants or revokes NoClip mode for the player |
| Enable !Respawn Command<br>`enable_!respawn_command` | `None` | Enable the !Respawn command Brings the player back to life |
| Enable !Setarmor Command<br>`enable_!setarmor_command` | `None` | Enable the !Set Armor command Sets the armor amount for the player |
| Enable !Setcash Command<br>`enable_!setcash_command` | `None` | Enable the !Set Cash command Sets the amount of cash for the player |
| Enable !Sethp Command<br>`enable_!sethp_command` | `None` | Enable the !Set Health command Sets the health amount for the player |
| Enable !Setspeed Command<br>`enable_!setspeed_command` | `None` | Enable the !Set Speed command Sets movement speed (slower or faster) |
| Enable !Slap Command<br>`enable_!slap_command` | `None` | Enable the !Slap command Slaps the player, causing minor damage |
| Enable !Strip Command<br>`enable_!strip_command` | `None` | Enable the !Strip Weapon command Removes the player's weapons |
| Enable !Timebomb Command<br>`enable_!timebomb_command` | `None` | Enable the !Time Bomb command Countdown then explosion; toggle again to defuse |

## Server Rules

| Setting | Default | What it does |
|---|---|---|
| Display On Player Activate<br>`display_on_player_activate` | `None` | Determines whether to display rules when a player connects. |
| Footer Message<br>`footer_message` | `None` | Defines the message displayed at the bottom of the rules page. Set to False to disable the footer message. |

## Teams Manager

| Setting | Default | What it does |
|---|---|---|
| Addon Name In Notifications<br>`addon_name_in_notifications` | `None` | Enables the addon name in notifications. |
| Enable Move All To Spectators Option<br>`enable_move_all_to_spectators_option` | `None` | Enables the Move All To Spectators menu option. |
| Enable Move Spectators To Teams Option<br>`enable_move_spectators_to_teams_option` | `None` | Enables the Move Spectators To Teams menu option. |
| Enable Shuffle Teams Option<br>`enable_shuffle_teams_option` | `None` | Enables the Shuffle Teams menu option. |
| Enable Spec Command<br>`enable_spec_command` | `None` | Enables the !spec command. Moves the player to the spectator team. |
| Enable Swap Teams Option<br>`enable_swap_teams_option` | `None` | Enables the Swap Teams menu option. |
| Enable Teams Command<br>`enable_teams_command` | `None` | Enables the !teams command. Opens Teams Manager menu. |
