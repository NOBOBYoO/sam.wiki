Player Reports lets players tell the admins about someone who breaks the rules. A
player reports with `!report`, and admins review the reports from `!reports`, or
from the **Player Reports** entry on the home page.

Anyone can report. Reviewing the reports needs the `player_reports` permission.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pr_home.png" width="352" alt="Player Reports: the open and reviewed counts">

## Making a report

A player types `!report` in the chat and sees the list of players to report.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pr_report_players.png" width="352" alt="A player's report: choose the player">

Then the reason, from the list in `settings/report_reasons.txt`:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pr_report_reasons.png" width="362" alt="The reasons, from settings/report_reasons.txt">

The default reasons are: Cheating / Hacking, Abusive voice chat, Abusive text chat /
Spam, Team killing / Griefing, Exploiting a map bug, Inappropriate name or spray,
and Other.

A player can also type it in one go: `!report <player> [reason]`. Without a reason,
the reason list opens.

The reporter is told the report was sent, and every admin with the permission is
told in the chat:

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pr_sent_hint.png" width="360" alt="The reporter is told"><br><sub>The reporter is told</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pr_sent_chat.png" width="360" alt="The admins are told in the chat"><br><sub>The admins are told in the chat</sub></td></tr></table>

**Cooldown:** a player must wait `report_cooldown` seconds (60 by default) between
two reports. A player who tries sooner sees *Please wait N seconds before reporting again.*, with
the time left in place of N.

## Reviewing reports

The list shows the open reports first. Each one shows the player, the reporter, the
reason and the date.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pr_list.png" width="360" alt="Open reports"><br><sub>Open reports</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/pr_view.png" width="353" alt="A report"><br><sub>A report</sub></td></tr></table>

From a report you can:

- **Mark as Handled:** the report moves to the reviewed list. If the reporter is
  online, they're told: *Your report of Dave was handled by an admin.*
- **Dismiss Report:** the report is closed without action.

Reviewed reports are kept in the history. A handled report can be reopened from
there, with **Reopen Report**. The history keeps the newest `reports_history_size`
reports (200 by default). Open reports are always kept.

## Notifications

When an admin with the permission joins, SAM tells them how many reports are open,
if there are any (`notify_admins_on_join`). Reporters are told when their report is
reviewed (`notify_reporter`).

## Console

```
sam_reports
```

Lists the open reports, with their numbers. See [[Console Commands]].

## Settings

| Setting | Default | What it does |
|---|---|---|
| `enable_report_command` | Enabled | Turns `!report` on and off for every player. |
| `report_cooldown` | 60 | Seconds between two reports from the same player. |
| `reports_history_size` | 200 | How many reviewed reports are kept. |
| `notify_admins_on_join` | Enabled | Tells admins about open reports when they join. |
| `notify_reporter` | Enabled | Tells the reporter when their report is reviewed. |

See also: [[Chat Commands]] · [[Admin Action Log]] · [[Admins and Permissions]]
