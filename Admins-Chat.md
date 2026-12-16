Admins Chat gives admins their own ways to talk: a formatted chat that shows team and
group, an `@` prefix to announce to the whole server, an `@a` prefix for the admins
only, and `@@` for a message in the middle of everyone's screen.

**Permission:** `admins_chat`. Super Admins can always use every prefix.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_admins_chat.png" width="489" alt="The three kinds of admin chat, as everyone sees them">

## Formatted chat

Every admin's message is reprinted with their team color, a dead or spectator tag,
and their group, so you can see who's talking at a glance:

```
(Moderators) Alice : gg everyone
```

`format_admin_chat` turns this on, and `hide_admin_group` hides the group name.

## Prefixes

| You type | Who sees it |
|---|---|
| `@Server restarts in 5 minutes` | Everyone, as an announcement from SERVER. |
| `@a Keep an eye on Dave please` | Only the online admins, as *ADMINS*. |
| `@@Round is live!` | Everyone, as a message in the middle of the screen. |

- **Announcements** (`enable_announce`) show as *SERVER*, with no admin name, unless
  `announce_anonymous` is turned off. Then the admin's name is included.
- **Admin channel** (`enable_admin_channel`) also accepts `@admin` in place of `@a`.
  Its messages show the sender's name.
- **Center messages** (`enable_center`) are off by default. Turn them on to let
  admins with the permission use `@@`.

`allow_custom_chat_colors` lets admins use color codes like `{red}` in their text.
SAM's own name and tags keep their colors either way.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `format_admin_chat` | Enabled | Reprint admin chat with team and group. |
| `hide_admin_group` | Disabled | Hide the group name on formatted chat. |
| `enable_announce` | Enabled | Allow the `@` prefix. |
| `enable_admin_channel` | Enabled | Allow `@a` and `@admin`. |
| `enable_center` | Disabled | Allow `@@`. |
| `announce_anonymous` | Enabled | Announcements show as SERVER, with no name. |
| `allow_custom_chat_colors` | Enabled | Let admins use `{color}` codes. |

Every setting is in the [[Settings Reference]].

See also: [[Chat Commands]] · [[Messages and Colors]] · [[Admins and Permissions]]
