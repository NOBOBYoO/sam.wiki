The questions that come up most, and what to check. If your problem isn't here, the [[Console Commands]] and the [[Admin Action Log]] are the next places to look.

## Getting in

**`!sam` says "You are not allowed to use SAM!"**
You're not an admin. Only admins can open SAM. If you're setting SAM up for the first time, follow [[First Admin Setup]].

**A menu says "You do not have permission to ..."**
Your admin profile doesn't have that permission. A Super Admin can add it in the [[Admins Manager]]. See [[Admins and Permissions]].

**An option says "This option is currently blocked!"**
The option is shown so you know it exists, but your permission, ban level or group doesn't allow you to use it. See [[Admins and Permissions]].

**Is SAM loaded?**
Type `sam_help` in the console. If the list appears, SAM is running. If not, see [[Installation]].

## Menus

**The numbers changed while I was looking.**
Menus refresh every few seconds, so counts and options stay current. Press the key again to use the new list.

**The dashed lines are the wrong length.**
Set `menus_separator_line_length`, up to 50. See [[Settings Reference]].

**There's no clock on the menu.**
The clock is controlled by `enable_menus_clock`, which is on by default.

## Players and penalties

**"This player is no longer on the server!"**
The player left while you were choosing. Pick someone else.

**"Action denied! Alice is immune to you."**
The player is an admin with equal or higher immunity than yours. Immunity is set in the [[Admins Manager]]. See [[Admins and Permissions]].

## Bans and mutes

**A banned player could still join while SAM wasn't loaded.**
With **Sync Engine Bans** off, which is the default, SAM enforces its bans only while it's loaded. Turn the setting on in the [[Ban Manager]]'s settings to also save bans to the server's own ban list, `cfg/banned_user.cfg`. Then bans hold while SAM isn't loaded.

**I can't unban someone.**
Unbanning needs ban level 3. The menu says *Only Admins with Ban Level 3 may Unban*. A Super Admin can raise your level in the admin profile. See [[Ban Manager]].

**A penalty is still on after the map changed.**
Only penalties set *Until Map Change* end when the map changes. Look at the penalty in the [[Mute and Gag]] list: if it's timed or permanent, it stays until it runs out or is removed.

## Reports

**Players can't use `!report`.**
Check the `enable_report_command` setting in the [[Player Reports]] settings. It's on by default.

**"Please wait N seconds before reporting again."**
The player reported recently. `report_cooldown` sets the wait, which is 60 seconds by default.

**I don't see the reports.**
Reviewing reports needs the `player_reports` permission. See [[Player Reports]].

## Settings

**I changed a setting and nothing happened.**
On/off settings change in the [[Settings Manager]] straight away. Numbers, text and lists are in `settings/settings.json`. SAM rewrites this file when it saves settings, so stop the server before you edit it. See [[Settings Reference]].

**A setting I want isn't in the menu.**
Only on/off settings are in the menu. The others are in the file.

## Addons

**Turning an addon off also turned others off.**
Those addons depend on it. The Addons Monitor asks first, and lists them. Choose **No, cancel** to keep them running. See [[Addons Monitor]].

**High Ping Kicker or Join Leave Messages doesn't work.**
Both depend on the [[Ban Manager]]. Enable it first.

**An addon's changes don't show up.**
Reload it: select it in the [[Addons Monitor]] and choose **Reload Addon**, or type `sam_addon reload <name>`.

**Where is the Object Spawner?**
It isn't part of SAM 0.7.0, so it isn't in the release's list of addons.

**The bot settings don't change.**
Some bot commands are `sv_cheats` protected, and the menu says so at the bottom of each page. See [[Bots Manager]].

## Logs and the console

**The Admin Action Log is empty, or says logging is disabled.**
Check `log_admin_actions`. Only Super Admins can read the log. See [[Admin Action Log]].

**The console shows lines starting `[SAM-DEBUG]`.**
These are SAM's developer debug output. They don't change how SAM works.

**I need to know what SAM did.**
Use the [[Admin Action Log]] for admin actions, and `sam_bans` and `sam_reports` for the current bans and reports.

See also: [[Data and Storage]] · [[Console Commands]] · [[Installation]]
