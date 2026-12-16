Server Rules shows your rules in a menu to anyone who types `!rules`. The rules are a plain text file, so you can change them without touching any code.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/rules_page.png" width="718" alt="The rules page, with the footer message">

## The rules file

Edit `settings/server_rules.txt`. Lines starting with `//` are comments, and aren't shown. Every other line is a rule. The default file looks like this:

```
// SAM - Server Rules
//
// This file contains the server rules displayed on the !rules page
// Add or remove a rule by editing this file.
// Changes are applied in real-time, no server/SAM restart needed.
//
// Keep rules short and descriptive.
// Lines starting with // are ignored.
//

Do not disrespect other players or administrators
Do not excessively spam the chat
Do not abuse the voice chat (loud noises or playing music/sounds)
Do not exploit any known game or map bugs
Cheating is strictly forbidden
```

Changes apply straight away: the file is read each time someone opens the rules.

## The footer

The line at the bottom of the page comes from the `footer_message` setting. It's a list of lines. The default is *Violation of these rules may lead to a kick or ban.* Set it to `False` to hide the footer.

## Showing the rules on join

With `display_on_player_activate` enabled, the rules are shown to each player when they connect. It's disabled by default.

## Commands

| Command | Who | Effect |
|---|---|---|
| `!rules` | Everyone | Shows the rules. |

Gagged players can still use chat commands such as `!rules`, while `gagged_can_use_commands` is enabled (it is by default). See [[Mute and Gag]].

## Settings

| Setting | Default | What it does |
|---|---|---|
| `display_on_player_activate` | Disabled | Shows the rules to each player when they connect. |
| `footer_message` | *Violation of these rules may lead to a kick or ban.* | The lines at the bottom. `False` hides them. |

See also: [[Chat Commands]] · [[Settings Reference]]
