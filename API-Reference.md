# API Reference

SAM's public API, generated from the docstrings of version 0.7.0. An addon
reaches it with `sam = es.import_addon('sam')`. See [[Writing an Addon]] for how
the pieces fit together, and [[Menu API]] for building menus.

Names are grouped by their kind: classes (with their methods), functions, and
values. Private names, starting with an underscore, are not listed.


## `Admin`

Class.

An admin: name, steamid, admin_since, super_admin, ban_level,
immunity_level, group and permissions.

### Constructor

```python
__init__(self, player, super_admin=False)
```

### `Admin.toggle_permission`

```python
toggle_permission(self, permission)
```

Toggle one of this admin's permissions.


## `DynamicAttributes`

Class.

Read-only snapshot view of a dictionary, exposed as attributes.

Used for config/settings-style data so you can write config.some_setting
instead of config['some_setting'] without risking accidental mutation.

### Constructor

```python
__init__(self, dictionary, lookup_key=None)
```

- `dictionary`: The dictionary to convert into object attributes
- `lookup_key`: If provided, and a value is a dict holding that key,
take value[lookup_key] instead of the whole dict

### `DynamicAttributes.get`

```python
get(self, key, default=None)
```

Mimics dict.get() for safe attribute access.


## `Group`

Class.

An admin group: name, ban_level, immunity_level, color and permissions
shared by its members.

### Constructor

```python
__init__(self, name)
```

### `Group.chat_name`

```python
chat_name(self)
```

The group name with its color, for chat messages.

### `Group.toggle_permission`

```python
toggle_permission(self, permission)
```

Toggle one of this group's permissions.


## `InputSystem`

Class.

Fluent Esc-style input box built on msg.inputbox.

The callback is called as callback(userid, input_text, extras); input_text
is the string entered, or False if empty. on_timeout(userid) is called if
the player doesn't submit in time. The timeout is clamped to 10-199 seconds
(default 30). Only one pending input per player (the last one sent wins).

### Constructor

```python
__init__(self, callback, extras=None)
```

- `callback`: Callable(userid, input_text, extras)
- `extras`: Optional value passed through to the callback

### `InputSystem.on_timeout`

```python
on_timeout(self, callback)
```

Set an optional callback for when the player doesn't submit in time.

### `InputSystem.send`

```python
send(self, userid)
```

Show the input box to the given player.

### `InputSystem.set_text`

```python
set_text(self, text)
```

Set the prompt shown in the box.

### `InputSystem.set_title`

```python
set_title(self, title)
```

Set the input box window title.

### `InputSystem.timeout_sec`

```python
timeout_sec(self, seconds)
```

Set the timeout in seconds (clamped 10-199); 0 for the default (30).


## `JSON_Database`

Class.

JSON Database System.

Saves and loads Python objects to/from JSON files. Writes go through a
temporary file and keep a .bak copy until the new file is in place, so an
interrupted save never leaves a half-written database behind; loading falls
back to that .bak copy if the main file is missing or unreadable.

### Constructor

```python
__init__(self)
```

### `JSON_Database.load`

```python
load(self, database, ignore_core_path=False)
```

Load the named SAM database.

- `database`: Database name, or a full file path
- `ignore_core_path`: Treat `database` as a full path when True
- Returns: Stored object (typically a dict). Empty dict if missing.

### `JSON_Database.save`

```python
save(self, database, data, ignore_core_path=False)
```

Store the given object as the named SAM database. Empty data removes
the database file.

- `database`: Database name, or a full file path
- `data`: Python object to store (typically a dict)
- `ignore_core_path`: Treat `database` as a full path when True
- Returns: None


## `LIST_TYPES`

set(iterable) --> set object

Build an unordered collection of unique elements.


## `MODULES`

A value: `('players_manager', 'addons', 'admins_manager', 'settings_manager')`


## `Menu`

Class.

One in-game menu: lines and options split into pages and shown to players.
Define it with add_line, add_option, next_page, etc.; an optional
build_function fills it again when it is rebuilt. send() shows it; when the
menu is updated or rebuilt, everyone currently viewing it sees the change.

Pass subject= when the menu represents one specific target (an admin, group,
player ban, etc.) so two admins can open different targets without
overwriting each other. Viewers of the same subject still share rebuilds.

delivery controls what happens when the player already has a menu open:
user (default), refresh, defer, hold, notify, interrupt.

### Constructor

```python
__init__(self, menu_id, callback=None, submenu=None, subject=None)
```

### `Menu.add_line`

```python
add_line(self, *lines)
```

### `Menu.add_option`

```python
add_option(self, obj, text, blocked=False)
```

### `Menu.add_options`

```python
add_options(self, options_list)
```

### `Menu.description`

```python
description(self, *lines)
```

### `Menu.footer`

```python
footer(self, *lines)
```

### `Menu.get_option_info`

```python
get_option_info(self, obj, page=None)
```

Get an option's data by choice number (on a page) or by its object.

### `Menu.get_page_options`

```python
get_page_options(self, page=None)
```

List of the options on the given page (default: the last page).

### `Menu.next_page`

```python
next_page(self)
```

### `Menu.players_profile_list`

```python
players_profile_list(self, status=None, handle_key=None, condition_function=None)
```

Add the players from the Profile System as options: online and offline
players on separate pages, or only one group when status is 'online' or
'offline'. With a handle_key, each option object is (handle_key, player).

### `Menu.send`

```python
send(self, target, page=1, rebuild=False, rebuild_arguments=None, delivery='user')
```

Show this menu to the given player(s). With rebuild, the build_function
runs first and every current viewer gets the rebuilt menu; otherwise
players viewing the same page are refreshed with the new content.

### `Menu.separator`

```python
separator(self)
```

### `Menu.set_timeout`

```python
set_timeout(self, timeout)
```

Set how long (seconds) the menu stays on screen without refreshing.
Clamped to 10-199. Use 0 for the default (10, kept alive by refresh).

### `Menu.title`

```python
title(self, text)
```


## `SQL_Database`

Class.

SAM's simple SQLite key/value storage, for subsystems that prefer a compact
SQL-backed store over JSON files.

### Constructor

```python
__init__(self)
```

### `SQL_Database.close`

```python
close(self, db_name)
```

Close the cached connection for the given logical database.

### `SQL_Database.close_all`

```python
close_all(self)
```

Close all cached connections.

### `SQL_Database.connection`

```python
connection(self, db_name)
```

The (cached) SQLite connection of a database, for custom tables.

### `SQL_Database.load`

```python
load(self, db_name, key)
```

Retrieve a stored value.

- `db_name`: Logical database name
- `key`: Storage key
- Returns: Stored Python object, or empty dict if missing

### `SQL_Database.save`

```python
save(self, db_name, key, data)
```

Persist a Python object under `key`.

- `db_name`: Logical database name
- `key`: Storage key
- `data`: Python object to persist
- Returns: None


## `VERSION`

A value: `'0.7.0'`


## `action_log`

The admin action log (one SQLite table).

Attributes: `connection`

### Constructor

```python
__init__(self)
```

### `action_log.close`

```python
close(self)
```

### `action_log.count`

```python
count(self)
```

### `action_log.get`

```python
get(self, entry_id)
```

The entry with the given id, or None.

### `action_log.log`

```python
log(self, admin, action, target=None, details='')
```

Record an admin action (does nothing while the log is disabled).

- `admin`: The admin's userid (None or 0 for the server console)
- `action`: Short action name, e.g. 'Kick', 'Ban', 'Remove Admin'
- `target`: A userid, SteamID, player/profile/admin object or text
- `details`: Extra text, e.g. a reason or a length

### `action_log.prune`

```python
prune(self, force=False)
```

Delete the entries older than 'admin_actions_log_days' (0 = never).

### `action_log.recent`

```python
recent(self, limit=50, offset=0, steamid=None)
```

The latest entries, newest first, as dicts. With a SteamID, only the
actions of that admin or on that player.


## `addons_monitor`

Keeps track of installed addons and their states, and handles loading and
unloading them as needed.

Attributes: `addons`, `home_page_options`

### Constructor

```python
__init__(self)
```

### `addons_monitor.addons_list`

```python
addons_list(self)
```

Return all known Addon objects.

### `addons_monitor.get_addon`

```python
get_addon(self, addon)
```

Return the Addon of the given basename, or None.

### `addons_monitor.import_addon`

```python
import_addon(self, addon)
```

Return the module of a loaded addon, or None if it isn't loaded.

### `addons_monitor.is_loaded`

```python
is_loaded(addon_basename)
```

Check whether an addon is loaded.

### `addons_monitor.save_database`

```python
save_database(self)
```

Save the addons metadata database.


## `admins`

Manage admin and group data, permission checks and immunity comparisons,
with helper functions to interact with admins and groups.

Attributes: `addons_permissions`, `admins`, `admins_permissions`, `groups`

### Constructor

```python
__init__(self)
```

### `admins.can_assign_group`

```python
can_assign_group(self, manager, group)
```

Whether `manager` may put admins into `group`: the group must be one
they manage, with no permission or ban level beyond their own.

### `admins.can_grant`

```python
can_grant(self, manager, permission)
```

A regular admin may only toggle permissions they have themselves.

### `admins.can_manage`

```python
can_manage(self, manager, target)
```

Whether `manager` may edit or remove `target` (an Admin or a Group).
Super Admins manage everything. A regular admin manages themselves,
admins with lower immunity, and groups with lower immunity than their
own; never a Super Admin.

### `admins.compare_immunity`

```python
compare_immunity(self, admin1, admin2, notify=True)
```

Check whether admin1 (usually the menu user) may act on admin2: True if
admin2 is not an admin, is admin1 themselves, or has lower immunity.
Super Admins are immune to everyone else.

- `notify`: Tell admin1 when admin2 is immune

### `admins.delete_group`

```python
delete_group(self, group)
```

Delete an admin group; its members are left without a group.

### `admins.effective_ban_level`

```python
effective_ban_level(self, admin)
```

The admin's ban level, raised by their group's if higher (SA: 3).

### `admins.effective_immunity`

```python
effective_immunity(self, admin)
```

The admin's immunity level, raised by their group's if higher.

### `admins.get_admin`

```python
get_admin(self, user)
```

Return the Admin object of the given user, or None.

### `admins.get_admin_group`

```python
get_admin_group(self, steamid)
```

Return the Group object of the given admin, or None.

### `admins.get_group`

```python
get_group(self, group_id)
```

Return the Group object of the given group id, or None.

### `admins.get_group_members_list`

```python
get_group_members_list(self, group)
```

Return the SteamIDs of the members of the given group.

### `admins.has_permission`

```python
has_permission(self, user, permission)
```

Whether the admin has the permission, directly or through their group.
Super Admins have every permission. Never notifies the player.

### `admins.is_admin`

```python
is_admin(self, user)
```

Return whether the user is an admin.

### `admins.is_allowed`

```python
is_allowed(self, user, permission, notify=True)
```

Check whether an admin may perform an action. For the 'ban_level'
permission, the admin's effective ban level (0-3) is returned instead.

- `user`: The admin (userid, SteamID, Player, Admin)
- `permission`: Permission name; a falsy value always allows
- `notify`: Tell the player when the permission is missing

### `admins.is_super_admin`

```python
is_super_admin(self, user)
```

Return whether the user is a Super Admin.

### `admins.list`

```python
list(self, arg=None)
```

Get a list of admins or groups:
- 'groups': a copy of the groups dictionary
- 'super_admins': the Super Admins
- 'online': the admins currently online
- (default): all admins

### `admins.max_ban_level`

```python
max_ban_level(self, manager)
```

Highest ban level the manager may set.

### `admins.max_immunity`

```python
max_immunity(self, manager)
```

Highest immunity level the manager may set (-1: none).

### `admins.new_admin`

```python
new_admin(self, player, super_admin=False)
```

Add the player as a new admin.

- `player`: playerlib.Player or PlayerProfile of the new admin
- `super_admin`: Whether the new admin is a Super Admin

### `admins.new_group`

```python
new_group(self, group)
```

Create a new admin group.

### `admins.register_new_permission`

```python
register_new_permission(self, permission)
```

Register a module/addon permission, adding it (disabled) to every admin
and group.

- `permission`: The permission name

### `admins.remove_admin`

```python
remove_admin(self, steamid)
```

Remove the given admin by SteamID.

### `admins.rename_group`

```python
rename_group(self, old_id, new_id)
```

Rename a group, moving its members to the new id.

### `admins.save_database`

```python
save_database(self)
```

Save both the admins and the groups databases.


## `cache`

Shared scratch storage used by SAM systems, modules and addons.

Attributes: `delays`, `inputsystem_pending`, `sounds`, `temp`

### Constructor

```python
__init__(self)
```


## `cancel_delay`

```python
cancel_delay(name)
```

Cancel a pending delay by name (no-op if it is not pending).


## `change_map`

```python
change_map(map_name)
```

Change the server map. Returns False if the map doesn't exist.


## `change_team`

```python
change_team(userid, new_team)
```

Move the player to the given team (1/'spec', 2/'terro', 3/'ct'), picking a
random player model and skipping the class selection panel.


## `chat_filter`

Registry of SAM chat filters, served by one ES say filter.

Attributes: `filters`, `main_filter_status`

### Constructor

```python
__init__(self)
```

### `chat_filter.delete`

```python
delete(self, filter_id)
```

Delete a chat filter and its instructions menu.

### `chat_filter.delete_menu`

```python
delete_menu(self, filter_id)
```

Delete the instructions menu of the given filter.

### `chat_filter.in_filter`

```python
in_filter(self, userid)
```

Return the id of the temporary filter the player is in, or False.

### `chat_filter.register`

```python
register(self, filter_id, first=False)
```

Register a chat filter (or return the existing one with that id).

- `first`: Run this filter before the others already registered
(e.g. one that blocks chat, before one that reprints it)

### `chat_filter.remove_user`

```python
remove_user(self, userid, filter_id)
```

Remove a player from a chat filter. Group entries such as '#admins' are
left alone. Empty temporary filters are deleted, and the player's
instructions page is closed.

### `chat_filter.remove_user_from_all`

```python
remove_user_from_all(self, userid)
```

Remove a player from every chat filter (e.g. on disconnect).


## `cmds`

Track and manage SAM's chat, client and server commands.

Attributes: `registered`, `usage`

### Constructor

```python
__init__(self)
```

### `cmds.chat`

```python
chat(self, command, block)
```

Register a chat command, available as !command and !sam_command.

- `command`: Command name without the '!' prefix
- `block`: Callable(userid, args)

### `cmds.client`

```python
client(self, command, block)
```

Register a client console command, available as sam_command.

- `command`: Command name without the 'sam_' prefix
- `block`: Callable(userid, args)

### `cmds.delete`

```python
delete(self, command)
```

Unregister a command (chat, client and server variants).

### `cmds.delete_all`

```python
delete_all(self)
```

Unregister every command registered through SAM.

### `cmds.exists`

```python
exists(self, command)
```

Check whether a command is registered.

### `cmds.is_disabled`

```python
is_disabled(userid)
```

Tell the player the command is disabled.

### `cmds.no_permission`

```python
no_permission(userid)
```

Tell the player they don't have permission to use the command.

### `cmds.server`

```python
server(self, command, block, usage='')
```

Register a server console command, available as sam_command.

- `command`: Command name without the 'sam_' prefix
- `block`: Callable(args)
- `usage`: Arguments and description, listed by sam_help

### `cmds.server_help`

```python
server_help(self)
```

Lines describing every SAM server console command.


## `debug`

```python
debug(lvl, *message)
```

Print debug lines when `lvl` matches the active DEVELOPER_MODE.


## `directories`

Holds all SAM paths (core, addons, settings, databases, sounds) and ensures
they exist on disk at startup.

Attributes: `addons`, `core`, `databases`, `json_database`, `settings`, `sounds`, `sql_database`

### Constructor

```python
__init__(self)
```

### `directories.ensure_exists`

```python
ensure_exists(self)
```

Create all SAM directories if they do not exist.


## `disable_autokick`

```python
disable_autokick(userid)
```

Disable the server autokick for the given player.


## `emit_sound`

```python
emit_sound(userid, sound, volume=1, attenuation=0.5)
```

Emit a sound from the given player.


## `find_userids`

```python
find_userids(text)
```

Return the userids matching a SteamID or a player name.

Matching is done in tiers, and the first tier with any match wins:
exact SteamID, exact name, case-insensitive name, then partial name.


## `format_text`

```python
format_text(text, remove_colors=False, remove_special=True, strip_text=True)
```

Format text for in-game display:
- replace {color} names with their color codes (or remove them)
- optionally remove special characters (\n, \t, \r)
- optionally trim leading and trailing spaces

- `text`: The input text
- `remove_colors`: If True, remove color codes instead of replacing them
- `remove_special`: If True, remove special characters
- `strip_text`: If True, trim leading and trailing spaces
- Returns: Formatted text


## `get_loaded_scripts`

```python
get_loaded_scripts()
```

Return a tuple of the paths of the loaded ES scripts (e.g. 'sam/sam').


## `get_player`

```python
get_player(user)
```

Return the playerlib.Player of the given user, or None if offline.


## `get_steamid`

```python
get_steamid(user)
```

Return the SteamID of the given user. A SteamID string is returned as is,
so this also works for offline players.


## `get_time`

```python
get_time(format_string, time_stamp=None)
```

Get the current time, or the given timestamp, in the given format.

Examples:
%d/%m/%Y, %H:%M:%S -> 06/12/2018, 09:55:22
%d %B, %Y          -> 12 June, 2018


## `get_userid`

```python
get_userid(target)
```

Return the userid of the given target, or None.

Accepts a userid (int or digit string), a SteamID, a player name (an exact
match, or a partial match that fits only one player), or any object with a
`userid` or `steamid` attribute (playerlib.Player, Admin, PlayerProfile).


## `hex_to_rgb`

```python
hex_to_rgb(hex_code)
```

Convert an RGB hex code to a decimal code string.

- `hex_code`: RGB hex code, e.g. "FF5733"
- Returns: Decimal values in the format "R G B"


## `home_page`

```python
home_page(userid)
```

Send SAM's home page to the user.


## `import_module`

```python
import_module(module)
```

Return the module of a loaded SAM module (e.g. 'players_manager').


## `is_script_loaded`

```python
is_script_loaded(script_path)
```

Check whether the given ES script is loaded.

Note: This is an alternative to es.exists('script', script_path), which
does not work for Python addons.


## `is_valid_steamid`

```python
is_valid_steamid(string)
```

Check whether the given value is a valid SteamID or SteamID3 string.


## `json_database`

JSON Database System.

Saves and loads Python objects to/from JSON files. Writes go through a
temporary file and keep a .bak copy until the new file is in place, so an
interrupted save never leaves a half-written database behind; loading falls
back to that .bak copy if the main file is missing or unreadable.

Attributes: `databases_dir`

### Constructor

```python
__init__(self)
```

### `json_database.load`

```python
load(self, database, ignore_core_path=False)
```

Load the named SAM database.

- `database`: Database name, or a full file path
- `ignore_core_path`: Treat `database` as a full path when True
- Returns: Stored object (typically a dict). Empty dict if missing.

### `json_database.save`

```python
save(self, database, data, ignore_core_path=False)
```

Store the given object as the named SAM database. Empty data removes
the database file.

- `database`: Database name, or a full file path
- `data`: Python object to store (typically a dict)
- `ignore_core_path`: Treat `database` as a full path when True
- Returns: None


## `log_action`

```python
log_action(admin, action, target=None, details='')
```

Shortcut to action_log.log (see it for the parameters).


## `map_list`

```python
map_list(return_all=False)
```

Return the installed maps, sorted. While Map Manager is enabled, its
blacklisted maps are left out unless return_all is True.


## `menu_system`

Drives all in-game SAM menus: shows them to players, tracks who has which
menu open, and turns keypresses (1-0) into the right action (option chosen,
previous/next page, or close). When a menu is updated or rebuilt, everyone
viewing it gets the new version.

Attributes: `cleanup_idle_seconds`, `history_max`, `lock`, `menus`, `pages_refresh_rate`, `pending`, `users`

### Constructor

```python
__init__(self)
```

### `menu_system.cleanup_unused_menus`

```python
cleanup_unused_menus(self, idle_seconds=None)
```

Remove menus that no one has had open for a while.

### `menu_system.clear`

```python
clear(self)
```

Forget all menus, players and pending menus, and stop the ticker.

### `menu_system.clear_pending`

```python
clear_pending(self, user)
```

Remove any deferred menu for the player.

### `menu_system.flush_pending`

```python
flush_pending(self, user)
```

Show the deferred menu, if any, once the player is out of menus.

### `menu_system.get_menu`

```python
get_menu(self, menu_or_id, subject=None)
```

Get a Menu by its id, or from a Menu/SubMenu instance.

### `menu_system.get_viewers`

```python
get_viewers(self, menu_id, page=None)
```

Who is viewing this menu: a list of (userid, page), or a list of userids
when a page is given.

### `menu_system.handle_choice`

```python
handle_choice(self, choice, user, force_close=False)
```

Process a player's menu keypress; or close their menu if force_close.

### `menu_system.is_user_busy`

```python
is_user_busy(self, user)
```

Return True if the player currently has a SAM menu open.

### `menu_system.remove_user`

```python
remove_user(self, userid)
```

Forget everything about a player (menus, history, pending menu).

### `menu_system.send_menu`

```python
send_menu(self, userid, menu_id, page=1, rebuild=False, rebuild_arguments=None, delivery='user', subject=None)
```

Show a registered menu to a player. Returns False if it is unknown.

### `menu_system.set_pending_replay`

```python
set_pending_replay(self, user, replay, level=None)
```

Store one menu replay for when the player closes their current menu.

Lower-priority pending (defer) is replaced by equal or higher priority.
High-priority pending (hold) is only replaced by another hold.


## `msg`

Helpers for sending every type of in-game message.

All methods accept the same targets: a userid, a name or SteamID, a player
filter ('#all', '#ct', '#admins', ...), any object with a userid/steamid
(playerlib.Player, Admin), or a list/tuple/set of those.

Attributes: `colors`, `inputbox_cache`, `spam`

### Constructor

```python
__init__(self)
```

### `msg.center`

```python
center(self, users, text)
```

Message in the center of the screen.

### `msg.chat`

```python
chat(self, targets, message, prefix=True, nametag=False, log=False)
```

Send a color-coded chat message.

- `targets`: Message targets (see class docstring)
- `message`: The message, can include {color} codes
- `prefix`: True for the chat_prefix setting, a custom prefix string,
or False for none
- `nametag`: Optional nametag shown after the prefix
- `log`: Also print the message to the console when sent to everyone
- Returns: None

### `msg.console`

```python
console(text, nametag=None)
```

Print a message to the server console with SAM's prefix.

- `text`: The message
- `nametag`: Optional tag identifying the source

### `msg.hud`

```python
hud(self, users, *text, **kwargs)
```

Hint message at the bottom center of the screen. Each argument after
`users` is a line.

- `prefix`: Header shown above the text (default: 'SAM');
`nametag` is accepted as an alias

### `msg.info`

```python
info(self, users, title, *lines)
```

Show text lines in the in-game info window.

### `msg.inputbox`

```python
inputbox(self, userid, title=None, description=(), callback=False, duration=30)
```

Open an input box in the player's Escape menu. The callback is called
with (userid, input_text), where input_text is the submitted string or
False if empty. Only one input box per player is active at a time;
opening another replaces the previous one. For a fluent API with extras
and on_timeout, use InputSystem.

- `userid`: Player to show the input box to
- `title`: Window title. Defaults to 'InputBox'
- `description`: Prompt or instructions; a string or a list of lines
- `callback`: Callable(userid, input_text). Required
- `duration`: Seconds before the box closes (10-199). Default 30

### `msg.is_spam`

```python
is_spam(self, text, targets=None)
```

Check whether a message was already sent to the same targets in the last
few seconds; if not, remember it so repeats are blocked.

### `msg.motd`

```python
motd(self, users, window_title, url_or_filepath, message_type=2)
```

Open the in-game MOTD browser window.

Message Types:
1 = URL
2 = Local File
3 = Info Window

### `msg.resolve_targets`

```python
resolve_targets(targets)
```

Resolve targets to a list of unique userids.

### `msg.side`

```python
side(self, users, *text)
```

Message on the side of the screen (key hint). Each argument is a line.

### `msg.text_window`

```python
text_window(self, users, title='SAM | ', message='No Message', color='white', time=10, level=1, mode=2)
```

Text window message at the top of the screen (Esc to open).

### `msg.top`

```python
top(self, users, message, color, level=1)
```

Message at the top left of the screen.

### `msg.vgui_panel`

```python
vgui_panel(self, users, panel_name, visible, data=None)
```

Show or hide a VGUI panel.


## `percent_of`

```python
percent_of(part, whole)
```

Return the percentage of part in whole.


## `player_list`

```python
player_list(*filters)
```

Same as userid_list(), but returns playerlib.Player objects.


## `profile_system`

Gather useful information about the players who play on the server.

Attributes: `database`, `records`

### Constructor

```python
__init__(self)
```

Load the players database and register the players already online.

### `profile_system.clear_inactive_players`

```python
clear_inactive_players(self)
```

Remove players who haven't been seen for three months. Admins are kept,
since their profile is what lists them as offline players.

### `profile_system.get_player`

```python
get_player(self, steamid)
```

Return the PlayerProfile of the given user, or None.

### `profile_system.is_registered`

```python
is_registered(self, steamid)
```

Check whether the given user is registered in the database.

### `profile_system.list_players`

```python
list_players(self, status=None)
```

Return registered players by status: 'online', 'offline' or all.

### `profile_system.register_player`

```python
register_player(self, userid)
```

Register an online player in the database. Called automatically when a
player joins the server; bots are never registered.

### `profile_system.save_database`

```python
save_database(self)
```

Save the players database (only the profiles that changed).

### `profile_system.update_player`

```python
update_player(self, userid)
```

Update an online player's name and last seen date.


## `read_file`

```python
read_file(file_path, default_content=None, default_file=None)
```

Read the given file and return its lines, skipping blank lines and lines
starting with //. If the file is missing and default content is given, the
file is created with it first.

- `file_path`: The file to read
- `default_content`: Lines to create the file with when missing
- `default_file`: Deprecated alias kept for compatibility (unused)
- Returns: List of lines


## `resolve_target`

```python
resolve_target(text)
```

Resolve the player typed in a console or chat command: a userid, a SteamID
(the player may be offline) or a name matching only one player.

- Returns: (steamid, name, error): error is a message when nobody, or more
than one player, matches


## `schedule_delay`

```python
schedule_delay(seconds, name, function, args=(), persistent=False)
```

Schedule `function(*args)` to run after `seconds`, under a unique name.

- `seconds`: Delay in seconds
- `name`: Unique identifier; an existing delay with this name is replaced
- `function`: Callable to run
- `args`: Tuple of arguments (a non-tuple value is passed as one argument)
- `persistent`: Keep the delay through map changes
- Returns: None


## `settings`

Manage SAM settings: load, synchronize, persist and provide runtime access.

Settings are kept in memory and saved to disk only when they change.
Modules/addons register their defaults with module_config(); stored values
are merged in and obsolete keys are pruned.

Attributes: `file_path`, `general`, `lock`, `modules`, `settings`

### Constructor

```python
__init__(self)
```

### `settings.get_value`

```python
get_value(self, module, key)
```

Return the effective value of a module setting: its current value, or
its default value when the current one is missing. None if unknown.

### `settings.help_window`

```python
help_window(self, userid, section)
```

Show a text window describing every setting of a section: its current
value, default value, type and description.

- `userid`: Player requesting the help window
- `section`: The general category name or a module basename
- Returns: None

### `settings.load_database`

```python
load_database(self)
```

Load the raw settings dictionary from disk.

### `settings.module_config`

```python
module_config(self, module, default_settings)
```

Register a module's default settings, or merge them with stored ones.

Missing keys are added, descriptions/defaults refreshed, obsolete keys
removed, and every entry is guaranteed a `current_value`.

- `module`: Module/addon basename
- `default_settings`: Dict of default settings for the module
- Returns: None

### `settings.save_database`

```python
save_database(self, update=False)
```

Persist settings to disk if they changed.

- `update`: When True, call update_settings() before saving
- Returns: None

### `settings.set_value`

```python
set_value(self, section, key, value)
```

Set a setting's current value and save it.

- `section`: The general category name, or a module basename
- `key`: Setting key
- `value`: New value
- Returns: True if the setting exists and was set, False otherwise

### `settings.toggle`

```python
toggle(self, section, key)
```

Flip a boolean setting and save it. Returns the new value or None.

### `settings.update_settings`

```python
update_settings(self)
```

Pull `current_value` fields from the file on disk into memory, so manual
edits to settings.json apply. Only known keys are synchronized.


## `sql_database`

SAM's simple SQLite key/value storage, for subsystems that prefer a compact
SQL-backed store over JSON files.

Attributes: `active_connections`, `databases_dir`

### Constructor

```python
__init__(self)
```

### `sql_database.close`

```python
close(self, db_name)
```

Close the cached connection for the given logical database.

### `sql_database.close_all`

```python
close_all(self)
```

Close all cached connections.

### `sql_database.connection`

```python
connection(self, db_name)
```

The (cached) SQLite connection of a database, for custom tables.

### `sql_database.load`

```python
load(self, db_name, key)
```

Retrieve a stored value.

- `db_name`: Logical database name
- `key`: Storage key
- Returns: Stored Python object, or empty dict if missing

### `sql_database.save`

```python
save(self, db_name, key, data)
```

Persist a Python object under `key`.

- `db_name`: Logical database name
- `key`: Storage key
- `data`: Python object to persist
- Returns: None


## `timestamp`

```python
timestamp()
```

Return the current Unix timestamp.


## `title`

```python
title(text)
```

Replace underscores with spaces and capitalize each word.


## `userid_list`

```python
userid_list(*filters)
```

Return the userids on the server matching any of the given filters
(#all, #human, #ct, #t, #alive, #dead, #spec, #bot, #admins).
No filters returns every userid.


## `write_file`

```python
write_file(file_path, lines)
```

Write the given lines to the given file.
