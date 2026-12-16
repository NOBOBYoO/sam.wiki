How to build menus in an addon with `sam.Menu`. Each example's picture is the
menu that example's code produces, captured from SAM running on a simulated server.

For how players use menus (keys, pages, blocked options), see [[The Menu System]].

```python
import es
sam = es.import_addon('sam')
```

---

## A first menu

```python
def greet_HANDLE(userid, choice, submenu):
    sam.msg.hud(userid, 'You chose %s' % choice)


menu = sam.Menu('greet', greet_HANDLE)
menu.title('Greetings')
menu.add_option('hello', 'Say Hello')
menu.add_option('bye', 'Say Goodbye')
menu.send(userid)
```

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_basic.png" width="352" alt="A basic menu">

- `sam.Menu(menu_id, callback)` creates a menu. The id identifies it, so sending a
  menu with the same id replaces the old one for everyone viewing it.
- `add_option(object, text)` adds a numbered option. The **object** is what the
  callback receives as `choice`: a string, a number, a tuple, a player, anything.
- The callback is called as `callback(userid, choice, submenu)`. `submenu`
  identifies the menu and page the player was on; `submenu.send(userid)` shows
  them that menu again.
- `send(target)` shows page 1. The target can be a userid, a SteamID, a name, a
  filter such as `'#all'`, `'#ct'` or `'#admins'`, or a list of these.

The header (`SAM v0.7.0` and the clock) and the `0. Close Menu` option are added
for you.

## Description, lines, separators and footer

```python
menu = sam.Menu('server_info', info_HANDLE)
menu.title('Server Info')
menu.description('Map: de_dust2', 'Players: 6/32')
menu.add_option('rules', 'Show the Rules')
menu.add_option('admins', 'Online Admins')
menu.separator()
menu.add_line('Need help? Type !report')
menu.footer('Have fun!')
menu.send(userid)
```

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_layout.png" width="352" alt="Description, lines, separator and footer">

| Method | What it adds |
|---|---|
| `title(text)` | The title, as ` :: text`, with the page counter `(1/3)` when there are several pages. |
| `description(*lines)` | Lines under the title, between separators, on every page. |
| `add_line(*lines)` | Plain text lines, on the current page. Use `' '` for an empty line. |
| `separator()` | A separator line, as long as the `menus_separator_line_length` setting. |
| `footer(*lines)` | Lines at the bottom, on every page. |

## Blocked options

A blocked option keeps its number but can't be chosen: it is drawn without the
item highlight, and pressing it shows `locked_option_message` instead of calling
the callback.

```python
menu = sam.Menu('map_vote', vote_HANDLE)
menu.title('Map Vote')
menu.add_option('de_dust2', 'de_dust2')
menu.add_option('de_inferno', 'de_inferno (played last)', blocked=True)
menu.add_option('cs_office', 'cs_office')
menu.locked_option_message = 'That map was played last!'
menu.send(userid)
```

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_blocked.png" width="352" alt="A blocked option"><br><sub>A blocked option</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_blocked.png" width="360" alt="Pressing 2"><br><sub>Pressing 2</sub></td></tr></table>

SAM uses this for options an admin lacks the permission for. For example, the
**Admin Actions Log** option is blocked for admins who aren't Super Admins.

## Pages

A page holds up to 7 options; keys 8, 9 and 0 are reserved for navigation. Add
more and SAM starts a new page on its own, with `9. Next Page` and
`8. Previous Page`:

```python
menu = sam.Menu('weapons', weapon_HANDLE)
menu.title('Weapons')
for weapon in ('AK-47', 'M4A1', 'AWP', 'Desert Eagle', 'USP', 'Glock', 'MP5',
               'P90', 'Scout', 'Galil', 'FAMAS', 'M3'):
    menu.add_option(weapon.lower(), weapon)
menu.send(userid)
```

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_pages_1.png" width="352" alt="Page 1"><br><sub>Page 1</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_pages_2.png" width="352" alt="Page 2"><br><sub>Page 2</sub></td></tr></table>

Start a new page yourself with `next_page()`, for example to keep sections apart:

```python
menu = sam.Menu('sections', weapon_HANDLE)
menu.title('Sections')
menu.add_line('[Pistols]')
menu.add_options(['USP', 'Glock', 'Desert Eagle'])
menu.next_page()
menu.add_line('[Rifles]')
menu.add_options(['AK-47', 'M4A1'])
menu.send(userid)
```

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_next_page_1.png" width="352" alt="Page 1"><br><sub>Page 1</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_next_page_2.png" width="352" alt="Page 2"><br><sub>Page 2</sub></td></tr></table>

`add_options(list)` adds several options at once: each item is either a value
(used as both object and text) or an `(object, text)` or `(object, text, blocked)`
tuple. To show fewer options per page, set `menu.max_lines` (1 to 7).

## Submenus and the 0 key

The third argument of `Menu` is the **parent** menu: a menu id such as
`'home_page'`, or the `submenu` your callback received. With a parent, key 0
reads `0. Previous Menu` and goes back to it, on the page the player left it.

```python
def shop_menu(userid):
    menu = sam.Menu('shop', shop_HANDLE, 'home_page')
    menu.title('Shop')
    menu.add_option('pistols', 'Pistols')
    menu.add_option('rifles', 'Rifles')
    menu.send(userid)


def shop_HANDLE(userid, choice, submenu):
    sub = sam.Menu('shop_' + choice, item_HANDLE, submenu)
    sub.title('Shop: %s' % choice.title())
    sub.add_option('first', 'First item')
    sub.add_option('second', 'Second item')
    sub.send(userid)


def item_HANDLE(userid, choice, submenu):
    # ... give the item, then show the same menu again
    submenu.send(userid)
```

<p align="center"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_submenu.png" width="872" alt=""></p>

Going back to `'home_page'` rebuilds it, so it always lists the addons enabled
right now. Each player's history remembers the page of their last 5 menus.

## Player lists

`players_profile_list()` adds every known player as an option: online players on
the first pages and offline players after them, alphabetically. The option
object is the player's profile (`.name`, `.steamid`, ...):

```python
def pick_HANDLE(userid, player, submenu):
    sam.msg.hud(userid, 'You picked %s' % player.name)


menu = sam.Menu('pick_player', pick_HANDLE)
menu.title('Pick a Player')
menu.players_profile_list()
menu.send(userid)
```

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_profiles_1.png" width="352" alt="Online players"><br><sub>Online players</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_profiles_2.png" width="352" alt="Offline players"><br><sub>Offline players</sub></td></tr></table>

| Argument | Effect |
|---|---|
| `status='online'` or `'offline'` | Only that group. |
| `handle_key=value` | Option objects become `(value, player)` tuples. |
| `condition_function=f` | Only players for which `f(player)` is true. |

## Live menus: rebuild for every viewer

Give a menu a `build_function` and send it with `rebuild=True`: SAM runs the build
function again, and **everyone who has that menu open** sees the new version,
each on the page they are on. Two admins watching the same vote see each other's
votes as they happen:

```python
VOTES = {'yes': 0, 'no': 0}


def vote_menu(userid):
    menu = sam.Menu('vote', vote_HANDLE)
    menu.build_function = vote_menu
    menu.title('Restart the round?')
    menu.add_option('yes', 'Yes (%d)' % VOTES['yes'])
    menu.add_option('no', 'No (%d)' % VOTES['no'])
    menu.send(userid)


def vote_HANDLE(userid, choice, submenu):
    VOTES[choice] += 1
    submenu.send(userid, rebuild=True)
```

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_vote.png" width="352" alt="Admin's menu after Alice voted Yes">

- The build function is called with the userid, or with `menu.build_arguments`
  when set.
- `menu.rebuild_on_refresh = True` rebuilds the menu on every refresh too (every 4
  seconds), for menus showing data that changes by itself, like a list of online
  players.
- Open menus are re-sent every 4 seconds, so they stay on screen. To show a menu
  for a fixed time instead, use `menu.set_timeout(seconds)` (10 to 199).

## One menu per target: `subject`

Menus with the same id are shared. When a menu is about one specific thing (an
admin's profile, a ban, a player), pass `subject=` so two admins can each open a
different one without replacing each other's screen. Viewers of the same subject
still share rebuilds:

```python
menu = sam.Menu('ban_profile', ban_profile_HANDLE, 'ban_manager',
                subject=steamid)
```

The full id becomes `ban_profile_<subject>`. `sam.menu_system.send_menu(userid,
'ban_profile', subject=steamid)` finds it again.

## When the player already has a menu open: `delivery`

`send()` normally replaces whatever menu the player has open. For menus that
appear by themselves (a vote, a report alert, the server rules on join), choose
how they arrive:

| `delivery=` | If the player is in another menu |
|---|---|
| `'user'` (default) | Replace it. For menus the player asked for. |
| `'interrupt'` | Replace it, and drop any menu that was waiting for them. |
| `'defer'` | Wait until they close it, then show this one. A later `defer` or `hold` replaces it. |
| `'hold'` | Wait like `defer`, but only another `hold` can replace it. |
| `'notify'` | Show `menu.notify_text` as a side message instead; without it, act like `defer`. |
| `'refresh'` | Only update players who already have this menu open. |

```python
menu = sam.Menu('rules', None)
menu.notify_text = ('Server rules updated!', 'Type !rules to read them')
menu.send('#human', delivery='notify')
```

## Other options

```python
menu = sam.Menu('plain', plain_HANDLE)
menu.header_text = False      # no "SAM v0.7.0 / clock" header
menu.close_option = False     # no 0 key: the player must choose an option
menu.title('Plain Menu')
menu.add_option(1, 'Accept')
menu.add_option(2, 'Decline')
menu.send(userid)
```

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/menuapi_plain.png" width="352" alt="Without header and close option">

| Attribute | Default | Effect |
|---|---|---|
| `header_text` | `True` | Show the `SAM v0.7.0` header and the clock. |
| `close_option` | `True` | Show key 0 (`Close Menu` or `Previous Menu`). |
| `pages_counter` | `True` | Show `(page/pages)` after the title. |
| `max_lines` | `7` | Options per page (1 to 7). |
| `locked_option_message` | `'This option is currently blocked!'` | Shown when a blocked option is pressed (`False` for nothing). |
| `is_static` | `False` | Build each page's text once and reuse it. |
| `notify_text` | `False` | Side message for `delivery='notify'`. |

## The menu system

`sam.menu_system` tracks every player's open menu:

| Call | Returns |
|---|---|
| `menu_system.is_user_busy(userid)` | Whether the player has a SAM menu open. |
| `menu_system.get_viewers(menu_id)` | `[(userid, page), ...]` of who has it open. |
| `menu_system.get_menu(menu_id, subject=None)` | The `Menu`, or `False`. |
| `menu_system.send_menu(userid, menu_id, page=1, rebuild=False, subject=None)` | Show a menu already built; `False` if unknown. |
| `menu_system.handle_choice(10, userid, force_close=True)` | Close the player's menu. |

See also: [[Writing an Addon]] · [[Messages and Colors]] · [[API Reference]]
