Almost everything in SAM happens in its menus: radio-style menus on the left of the
screen, driven with the number keys. This page explains how they work. To build
your own, see [[Menu API]].

## Opening SAM

Type **`!sam`** in the chat (or `!sam_sam`), or bind a key to the `sam_menu`
console command:

```
bind F3 sam_menu
```

Only admins can open SAM; anyone else is told *You are not allowed to use SAM!*.
While the server has no admins yet, `!sam` starts the [[First Admin Setup]].

## Anatomy of a menu

<p align="center"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/annotated_home_page_1.png" width="696" alt=""></p>

| Part | What it is |
|---|---|
| **Header** | `SAM v0.7.0` and the server's time (turn the clock off with the `enable_menus_clock` setting). |
| **Title** | The menu's name, with `(page/pages)` when it has more than one page. |
| **Options** | Numbered 1 to 7 and drawn in the brighter item color. Press the number to choose. |
| **Text lines** | Information, section names like `:: Addons`, tips. They can't be chosen. |
| **Navigation** | `9. Next Page`, `8. Previous Page`, and `0. Close Menu` or `0. Previous Menu`. |
| **Separators** | Dashed lines between sections (length: `menus_separator_line_length`). |

## The keys

| Key | Does |
|---|---|
| **1 to 7** | Choose an option. |
| **8** | Previous page, when there is one. |
| **9** | Next page, when there is one. |
| **0** | `Previous Menu`: back to the menu you came from, on the page you left it. `Close Menu`: close SAM (on menus with no parent, like the home page). |

Keys that do nothing on the current page (an empty number, `9` on the last page)
just show the same page again.

## Moving through the menus

Choosing an option opens the next menu, and `0` walks back up. Here is a slap,
from `!sam` to the player getting slapped:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/flow_slap.png" width="880" alt=""></p>

Actions bring you back to a useful place afterwards: after a slap the damage menu
stays open, so you can slap again, and after a kill you're back on the player
list, ready for the next player.

SAM remembers which page you were on in your last 5 menus, so `0` returns you to
the exact page you left. Going back to the home page always rebuilds it, so it
lists the addons enabled right now.

Many menus also have a chat command that skips straight to them:
`!slap` opens the player list for Slap, and `!slap Bob 10` slaps Bob directly. See
[[Chat Commands]].

## Blocked options

An option you can't use right now is still listed, without the item highlight,
so you can see it exists. Pressing it tells you why:

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/regular_admins_manager.png" width="352" alt="A regular admin: option 7 is blocked"><br><sub>A regular admin: option 7 is blocked</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_blocked.png" width="360" alt="Pressing 7"><br><sub>Pressing 7</sub></td></tr></table>

SAM blocks options when you lack a permission (above, the **Admin Actions Log**
is for Super Admins only), when a ban level is too low to unban, or when an
action doesn't apply.

When you choose something your permissions don't allow, SAM tells you in a hint
and keeps you in the menu:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_no_permission.png" width="553" alt="No permission">

## Menus are live

Open menus update by themselves:

- **Every 4 seconds** an open menu is sent again, so it never times out, and the
  clock stays current.
- **When something changes**, every admin looking at that menu sees it at once.
  If two admins have the General Settings open and one turns a setting off, the
  other sees it change, each staying on their own page.
- **After a map change**, the menu you had open comes back on the same page.
- **Menus about one thing** (an admin's profile, a ban, a player's mutes) are kept
  apart per target, so two admins can work on different players at the same time
  without replacing each other's screen.

## Typing in the chat

Some steps need text: a group name, the rcon password, a custom reason. SAM then
shows an **instructions page** and reads your next chat message. The message is
**not** shown in the chat.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/admin_group_creation.png" width="360" alt="Creating a group"><br><sub>Creating a group</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/first_admin_rcon.png" width="360" alt="First Admin Setup"><br><sub>First Admin Setup</sub></td></tr></table>

Type the text and press Enter, or choose **Cancel Operation** to stop.

## Messages

SAM answers in a few places on the screen:

| Where | Used for |
|---|---|
| **Hint** (bottom center) | Confirmations and errors: *Bob has been kicked*, *You do not have permission...* |
| **Chat** | Announcements everyone sees: bans, mutes, `@` announcements, reports. |
| **Side** (right) | Short notices, such as the Bomb Countdown and High Ping Kicker warnings. |
| **Center** | `@@` center messages from [[Admins Chat]]. |
| **Text window** (Esc) | Long text: the settings help windows. |

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_example.png" width="437" alt="A hint">

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_example.png" width="452" alt="SAM in the chat">

## When another menu is open

SAM doesn't push menus at you while you're busy. Menus that open by themselves
(the server rules on join, for example) wait until you close the menu you have
open. When SAM is unloaded, any SAM menu you have open closes, and a hint tells
you why.

See also: [[Chat Commands]] · [[Admins and Permissions]] · [[Menu API]]
