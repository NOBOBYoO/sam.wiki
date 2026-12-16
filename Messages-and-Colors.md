SAM talks to players in several ways. Each has its own place on the screen and its own look. Colors are written as a name in braces, such as `{red}`, and SAM turns them into the game's chat colors.

## The ways SAM talks

| Way | Where it shows | Used for |
|---|---|---|
| **Chat** | The chat area, after the chat prefix (`{red}SAM` by default). | Announcements, bans, penalties and admin chat. |
| **Hint** | The box at the bottom of the screen, with `--< SAM >--` above the text. | Replies to what a player did, such as *This option is currently blocked!* |
| **Side** | The side of the screen. | Short lines that change, such as a bomb countdown. |
| **Center** | The middle of the screen, as a large line. | Short announcements, such as *Round is live!* |
| **Top** | The top-left corner, in a color you choose. | Short messages. |
| **Console** | The server console. | Messages from SAM's commands. |
| **Info window** | A window in the game, with the text from `settings/info_window.txt`. | Longer information for players. |
| **Text window** | A window with text. | Help for the settings. |
| **MOTD** | A window showing a web page. | Pages from the web. |
| **Input box** | A box that asks for text, opened by `sam_inputbox`. | Entering a value that doesn't fit a menu. |

Examples, as the game shows them:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_blocked.png" width="394" alt="A hint: the blocked option">

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_example.png" width="452" alt="A chat message, with colors">

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_loaded.png" width="240" alt="SAM loaded, in the chat">

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_rcon_confirmed.png" width="874" alt="The hint after RCON is confirmed">

## Who gets a message

| Target | Who |
|---|---|
| `'#human'` | Every human player. |
| `'#admins'` | Every online admin. |
| `'#all'`, `'#ct'`, `'#t'`, `'#spec'`, `'#alive'`, `'#dead'` | Players in those groups. |
| A player's userid | That player only. |

A hint or a menu goes to the players it's sent to, usually one.

## Colors

Write a color's name in braces: `{lime}Bob{default} was slapped`. A color lasts until the next color or the end of the message. `{default}` goes back to SAM's own color.

The team colors are `{t}` (Terrorists), `{ct}` (Counter-Terrorists), `{spec}` (spectators) and `{default}`. The table below shows every color name SAM knows, with its light and lighter shades.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/palette.png" width="880" alt="The colors SAM knows">

## Settings

| Setting | Default | What it does |
|---|---|---|
| `chat_prefix` | `{red}SAM` | The prefix at the start of each chat message. `False` for none. |
| `menus_separator_line_length` | 35 | The length of the dashed lines in menus, up to 50. |
| `enable_menus_clock` | Enabled | The clock in the top-right corner of menus. |

Admins Chat has its own `allow_custom_chat_colors` setting, which controls whether admins can use color codes in their messages. See [[Admins Chat]].

## Writing messages in an addon

Use the message methods of `sam.msg` (see [[Writing an Addon]]):

```python
sam.msg.chat('#admins', '{lime}Bob {default}needs a look.')
sam.msg.hud(userid, 'This option is currently blocked!')
sam.msg.console('Bob was kicked.')
```

Keep hints short. A hint is a single box at the bottom of the screen, and long lines are hard to read in it.

See also: [[Menu API]] · [[Admins Chat]] · [[API Reference]]
