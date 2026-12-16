The Ban Manager bans online and offline players for a set time, or permanently,
with a reason. It lists the bans, keeps a history by year and month, and lifts
bans. It's the **Ban Manager** entry under *Addons* on the home page.

**Permission:** your **ban level** (see [[Admins and Permissions]]). Level 1 or more
opens the Ban Manager, and the level decides which lengths you can use.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bm_home.png" width="352" alt="The Ban Manager">

## Menu options

| Option | What it does |
|---|---|
| 1. Ban a Player | Choose a player, a length and a reason. |
| 2. Banned Players List | Every active ban. Select one to see its details. |
| 3. Ban History | Every ban ever made, by year and month. |

## Banning a player

1. **Choose the player.** Online players come first, then offline players (from the
   player profiles, so you can ban someone who has left).
2. **Choose the length.** Your ban level decides what you see.
3. **Choose a reason.** The reasons come from `settings/ban_reasons.txt`, which you
   can edit at any time (one reason per line, lines starting with `//` are ignored).

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bm_player_list.png" width="352" alt="Choose a player to ban"><br><sub>Choose a player to ban</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bm_ban_reason.png" width="360" alt="Choose the reason"><br><sub>Choose the reason</sub></td></tr></table>

A player who is online is kicked straight away. Everyone is told in the chat, with
the length and the reason.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bm_ban_length.png" width="360" alt="Choosing a length: each page is a ban level">

## Ban lengths

| Ban level | Lengths |
|---|---|
| 1 | 5 Minutes, 30 Minutes, 1 Hour, 3 Hours, 12 Hours, 1 Day |
| 2 | 3 Days, 1 Week, 1 Month, 3 Months, 6 Months, 1 Year |
| 3 | Permanent |

Level 3 can also use every length of levels 1 and 2. Only level 3 can unban.

## Who can be banned

A ban is refused, with the reason shown, when:

- the target is you: *You cannot ban yourself!*
- the target is a Super Admin: *Super Admins cannot be banned!*
- the target has equal or higher immunity: *This player is immune to you!*
- the target is already banned: *This player is already banned!*

## Banned players and unbanning

The **Banned Players List** shows every active ban. Select a ban to see its profile:
the player, their SteamID, the length, the date, the expiry, the admin who made it,
and the reason.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/ban_profile.png" width="353" alt="A ban profile: only a level 3 admin can unban">

**Unban Player** lifts the ban. Admins below ban level 3 see *Only Admins with Ban
Level 3 may Unban*, and the option is blocked. Unbanning is announced in the chat:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_unban.png" width="547" alt="The unban announcement">

Bans expire on their own, and SAM removes expired bans.

## Ban history

**Ban History** lists the years that have bans, then the months of the year you pick,
then every ban of that month, oldest first. The number next to a month or a player
is how many bans they got in that period.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bm_history_year.png" width="352" alt="Years with bans"><br><sub>Years with bans</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/bm_history_month.png" width="352" alt="Months of a year"><br><sub>Months of a year</sub></td></tr></table>

The history grows forever, so it's kept in SQLite (`databases/sql/sam.db`) rather
than in one file. Old JSON logs are imported the first time SAM runs this version
and renamed `*.migrated`.

## Kicks and announcements

A banned player who tries to join is kicked with the reason:

- Temporary: *You were banned from the server for 1 Day. (Reason: ...)*
- Permanent: *You are permanently banned from the server!*

Everyone sees the ban in the chat:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_ban.png" width="789" alt="The ban announcement, as everyone sees it">

## Console

```
sam_ban <steamid/player> <minutes, 0 = permanent> [reason]
sam_unban <steamid>
sam_bans
```

`sam_ban` checks the same rules as the menu. `sam_unban` takes a SteamID, because
the player may be offline. `sam_bans` lists the active bans. See
[[Console Commands]].

## Syncing with the server's own ban list

The setting **Sync Engine Bans** (off by default) also adds SAM's bans to the
server's own ban list, `cfg/banned_user.cfg`, and removes them when they're lifted.
Bans then also hold while SAM isn't loaded. See [[Settings Reference]].

See also: [[Admins and Permissions]] · [[Mute and Gag]] · [[High Ping Kicker]]
