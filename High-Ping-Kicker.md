High Ping Kicker keeps players with a bad connection from spoiling the game for everyone. A player whose ping stays above the limit is warned, again and again. After the last warning, the player is banned for a few minutes. Admins are not warned, unless you change `exempt_admins`.

**Needs:** the [[Ban Manager]]. Without it, a player is kicked instead of banned.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hpk_warning.png" width="360" alt="The first warning"><br><sub>The first warning</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hpk_final.png" width="360" alt="The final warning"><br><sub>The final warning</sub></td></tr></table>

## How it works

1. A player's ping goes above `minimum_ping_limit` (120 by default).
2. The player is warned at the side of the screen, once every `warning_interval` seconds (30 by default), while the ping stays high.
3. After `maximum_warnings` warnings (3 by default), the player is banned for `ban_length` minutes (5 by default), through the [[Ban Manager]].
4. When the ping comes back down, the warnings are reset.

The warnings read *Warning: Your ping is too high!*, followed by *This is your first warning!*, *This is your second warning!*, or *This is your third and final warning!*

The ban is a normal ban in the [[Ban Manager]], so it can be lifted there.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `minimum_ping_limit` | 120 | The ping, in milliseconds, above which a player is warned. |
| `warning_interval` | 30 | Seconds between two warnings. |
| `maximum_warnings` | 3 | Warnings before the ban. |
| `ban_length` | 5 | Length of the ban, in minutes. |
| `exempt_admins` | Enabled | Admins are never warned or banned for ping. |

Every setting is in the [[Settings Reference]].

See also: [[Ban Manager]] · [[Other Addons]] · [[Addons Monitor]]
