An addon adds a feature to SAM. It's a folder with a Python file and a small metadata file. SAM finds it, lists it in the [[Addons Monitor]], and loads or unloads it when an admin chooses.

The easiest way to start is to copy the Example Addon, which ships with SAM in `addons/example_addon/`, and change it. See [[Other Addons]].

> SAM is written for **Python 2.5**, the version EventScripts embeds. Don't use features from later versions: no `str.format()`, and write `except Exception, e:` rather than `except Exception as e:`.

## Folder layout

Each addon has its own folder, named after its basename, with two files inside:

```
sam/addons/hello/
    hello.py      the code
    hello.json    the metadata
```

## The metadata file

`hello.json` describes the addon to the Addons Monitor. The fields are the ones the Example Addon uses:

```json
{
  "basename": "hello",
  "name": "Hello",
  "description": ["Says hello in the chat"],
  "version": "1.0.0",
  "author": "Your name",
  "state": false,
  "locked": false,
  "home_page_option": false,
  "addon_url": false
}
```

| Field | Meaning |
|---|---|
| `basename` | The folder and file name, in lowercase with underscores. |
| `name` | The name shown in menus. |
| `description` | A list of lines shown on the addon's screen. |
| `version`, `author` | Shown on the addon's screen. |
| `state` | `false` for disabled when SAM first finds it. |
| `locked` | `true` to let only Super Admins change it. |
| `home_page_option` | Whether the addon gets an entry on the home page. The Example Addon sets it to `true`. |
| `addon_url` | A link shown with the addon, or `false`. |
| `depends_on` | Optional. A list of other addons this one needs, such as `["ban_manager"]`. |

## The code

This is a trimmed version of the Example Addon's pattern: a chat command that opens a menu, and a setting.

```python
# -*- coding: utf-8 -*-
"""
SAM Addon | Hello

Says hello in the chat, and offers a small menu.
"""

from __future__ import with_statement

import es

sam = es.import_addon('sam')

# The setting appears in the Settings Manager, and in settings.json.
sam.settings.module_config('hello', {
    'greeting': {
        'description': ['The word said when a player picks it.'],
        'current_value': 'Hello',
    },
})


def load():
    """Called by EventScripts when the addon is loaded."""

    sam.msg.console('Loaded Hello Addon')
    sam.cmds.chat('hello', hello_cmd)


def unload():
    """Called by EventScripts when the addon is unloaded."""

    sam.msg.console('Unloaded Hello Addon')
    sam.cmds.delete('hello')


def hello_cmd(userid, args):
    """!hello opens the addon's menu."""

    hello_menu(userid)


def hello_menu(userid):
    menu = sam.Menu('hello_menu', hello_HANDLE, 'home_page')
    menu.title('Hello')
    menu.description('Pick a word to say:')
    menu.add_option('Hello', 'Say hello')
    menu.add_option('Goodbye', 'Say goodbye')
    menu.footer('Press 0 to return to SAM home')
    menu.send(userid)


def hello_HANDLE(userid, choice, submenu):
    """The callback gets (userid, choice, submenu) for every choice."""

    sam.msg.chat(userid, '{red}%s' % choice)
    submenu.send(userid)
```

Enable the addon in the [[Addons Monitor]], or with `sam_addon enable hello` in the console. After you change its files, `sam_addon reload hello` loads the changes.

## What the API gives you

| To do this | Use |
|---|---|
| Register a chat command | `sam.cmds.chat(name, function)`. The function is called as `function(userid, args)`. |
| Remove a command | `sam.cmds.delete(name)`. |
| Add a setting | `sam.settings.module_config(module, defaults)`, then read it with `sam.settings('module').key`. |
| Build a menu | `sam.Menu(id, callback, back_id)`. The callback is `callback(userid, choice, submenu)`. See [[Menu API]]. |
| Send a chat message | `sam.msg.chat(target, text)`. The target is a player, or `'#human'`, `'#admins'` and so on. |
| Send a hint or a side message | `sam.msg.hud(userid, text)` and `sam.msg.side(userid, text)`. |
| Show a centered or top-left message | `sam.msg.center(userid, text)` and `sam.msg.top(userid, text, color)`. |
| Show a web page | `sam.msg.motd(userid, title, url)`. |
| Log to the console | `sam.msg.console(text)`. |
| Find a player | `sam.get_player(userid)`. |
| Check a permission | `sam.admins.is_allowed(userid, 'permission')`. |
| Check immunity | `sam.admins.compare_immunity(admin1, admin2)`. It's `True` when admin1 may act on admin2. |
| Record an admin action | `sam.log_action(admin, action, target, details)`. See [[Admin Action Log]]. |
| Read a text file | `sam.read_file(path, default_lines)`. The path can be built from `sam.directories.settings`. |
| Keep data | `sam.json_database.load(name)` and `sam.json_database.save(name, data)`, which use `databases/json/`. |

An event handler is a function named after the game event, with the event as its only argument. The Example Addon's server rules addon uses `player_activate(ev)` this way.

The full list, with every function's signature and docstring, is in the [[API Reference]].

## Rules for a well-behaved addon

- **Unload cleanly.** `unload()` must remove every command, delay and event the addon added. Otherwise, a reloaded addon runs twice.
- **Check permissions** before any action, and tell the admin when a check fails.
- **Check immunity** before acting on a player, with `compare_immunity`.
- **Log admin actions** with `sam.log_action`, so they show up in the [[Admin Action Log]].
- **Use SAM's messages** (`sam.msg`), so the chat prefix and colors stay consistent. See [[Messages and Colors]].

See also: [[Addons Monitor]] · [[Menu API]] · [[API Reference]] · [[Testing]]
