SAM manages its own admins, so the first one has to be created somehow. The
**First Admin Setup** lets the server owner take the **Super Admin** role from
inside the game, proving ownership with the server's rcon password.

## In the game

1. Join the server and type **`!sam`** in the chat. While SAM has no admins, this
   opens the setup instead of the home page:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/first_admin_setup.png" width="880" alt="First Admin Setup">

2. Press **1** (*Yes, assign me as Super Admin*). SAM asks for the rcon password:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/first_admin_rcon.png" width="616" alt="RCON verification">

3. Type the server's exact `rcon_password` in the chat and press Enter. The
   password is **never shown in the chat**: SAM reads your message and hides it.

4. If the password matches, you're the first Super Admin and SAM's home page
   opens:

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_rcon_confirmed.png" width="360" alt="The confirmation"><br><sub>The confirmation</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/home_page_1.png" width="352" alt="The home page"><br><sub>The home page</sub></td></tr></table>

If the password is wrong, the setup is canceled (*RCON Password incorrect!
Operation canceled!*) and you can start again with `!sam`. Press **2**, or
**Cancel Operation** on the password page, to stop without changing anything.

> [!IMPORTANT]
> The server must have an `rcon_password` set, in `server.cfg` for example. With
> no rcon password, the in-game setup can't succeed: use the console instead.

## From the server console

If you have access to the server console (or rcon), you can skip the in-game
setup:

```
sam_admin_add <steamid or player name> super
```

```
] sam_admin_add Admin super
[21:37:01][SAM] Admin ([U:1:1001]) is now a Super Admin
```

The player can be given by name or userid if they're on the server, or by
SteamID even if they're offline. Use the SteamID the way the server shows it,
`[U:1:24691]` (type `status` in the console to see the players' SteamIDs). See
[[Console Commands]].

## Next steps

- Add the rest of your staff in the [[Admins Manager]], with their own permissions,
  or organize them into groups. [[Admins and Permissions]] explains how
  permissions, immunity and ban levels work.
- Pick the addons you want in the [[Addons Monitor]].
- Look through the [[Settings Manager]].

SAM always keeps at least one Super Admin: the last one can't be removed or lose
the role.
