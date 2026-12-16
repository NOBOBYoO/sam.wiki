The Settings Manager shows every setting SAM has, and lets you turn on/off settings
on and off during play. It's option **4** on the home page.

**Permission:** `settings_manager`.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/sm_home.png" width="352" alt="The Settings Manager">

## Sections

The menu has two kinds of section:

- **General Settings:** SAM as a whole, such as the `!admins` and `!rcon` commands,
  the menus clock, and whether admin actions are logged.
- **Modules & Addons Settings:** one entry per module. Each entry lists that
  module's on/off settings. Modules with no such settings are left out.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/sm_general.png" width="360" alt="General Settings, page 1"><br><sub>General Settings, page 1</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/sm_ban_manager.png" width="352" alt="Ban Manager"><br><sub>Ban Manager</sub></td></tr></table>

Each list also has a **Help Window** entry. See below.

## Turning a setting on or off

Select a setting to flip it. The menu redraws with the new value, and the change is
logged as *Setting* in the [[Admin Action Log]]. Changes take effect straight away.

Only on/off settings can be changed in the menu. Numbers, text and lists are not in
the menu. To change them, edit `settings/settings.json` while the server is stopped
(see [[Settings Reference]] for every key and its default).

## The help window

Select **Help Window** to see every setting of the section, in a text window that
opens in the game. Each entry shows the setting's name, its current value, its
default, its type and a description. The window closes by itself after about 15 seconds.

The help window is the quickest way to see a setting you can't change in the menu:
numbers such as the High Ping Kicker's warning interval are listed there with their
current values.

## Where to find the reference

Every setting, with its default and what it does, is in the [[Settings Reference]].

See also: [[Addons Monitor]] · [[Admins Manager]] · [[Admin Action Log]]
