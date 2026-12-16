The Admins Manager adds and removes admins, creates and edits admin groups, and
sets what each admin may do. It's option **3** on the home page. Super Admins also
find the [[Admin Action Log]] here.

**Permission:** `admins_manager`. A regular admin with it can only change admins
and groups they outrank, and can only grant permissions they have themselves. The
full rules are in [[Admins and Permissions]].

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_home.png" width="352" alt="The Admins Manager">

## Menu options

| Option | What it does |
|---|---|
| 1. Add New Admin | Make a player an admin. Online players first, then offline ones. |
| 2. Remove An Admin | Remove an admin. Regular admins can't remove Super Admins. |
| 3. Admins Profile Editor | Edit an admin's group, levels and permissions. |
| 4. Create a Group | Make a new admin group, named in chat. |
| 5. Delete a Group | Delete a group. Its members are left without a group. |
| 6. Groups Profile Editor | Edit a group's members, name, color, levels and permissions. |
| 7. Admin Actions Log | Super Admins only: see [[Admin Action Log]]. |

Super Admins are marked `[Super Admin]` in the admin lists. In lists of players,
online players come first, then offline ones.

## Adding and removing admins

**Add New Admin** lists the players on the server first, then the players SAM
knows from the player profiles, so you can add someone who is not online. Pick a
player and the admin is created. Set their group, levels and permissions in the
profile editor afterwards.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_add_list.png" width="352" alt="Add New Admin: online players first, then offline players">

The first Super Admin is made by [[First Admin Setup]]. Later Super Admins are
made here, from the profile editor's **Super Admin** option, which only Super
Admins can change.

SAM always needs one Super Admin. If you try to remove the last one, SAM refuses:
*SAM requires one Super Admin to function properly*.

From the console, `sam_admin_add <steamid/player> [super]` and
`sam_admin_remove <steamid/player>` do the same (see [[Console Commands]]).

## The profile editor

Pick an admin to open their profile. It has three pages.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_profile_admin_1.png" width="360" alt="Page 1: identity, group, levels"><br><sub>Page 1: identity, group, levels</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_profile_admin_2.png" width="360" alt="Page 2: core permissions"><br><sub>Page 2: core permissions</sub></td></tr></table>

On page 1:

- **Super Admin:** Yes or No. Only Super Admins can change it.
- **Admin Group:** the group the admin belongs to, or *None*. Regular admins can
  only assign groups they manage (see [[Admins and Permissions]]).
- **Ban Level:** 0 to 3. Each press moves the level up by one, and wraps back to 0
  after the highest level you may give. It decides the ban lengths the admin can
  use: see [[Ban Manager]].
- **Immunity Level:** 0 to 100. Admins with equal or higher immunity can't be
  acted on by this admin. Regular admins can't set it above their own minus one.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_immunity.png" width="373" alt="Choosing an immunity level: 0 to 100, in pages of 7">

- **Addons Permissions:** a submenu with the addon permissions (Admins Chat, Bots
  Manager, Map Manager, Mute Gag, Player Reports, Teams Manager).

On pages 2 and 3, each core permission is listed with Yes or No: Addons Monitor,
Admins Manager, Kick Players, Players Manager, Rcon Command and Settings Manager.
Selecting one flips it. A regular admin can only switch on a permission they have
themselves. Selecting one they don't have does nothing.

## Groups

A group shares permissions, levels and immunity with its members. An admin's
effective values are their own, raised to the group's where the group's are
higher. An admin belongs to one group at most.

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_group_editor.png" width="358" alt="Groups Profile Editor"><br><sub>Groups Profile Editor</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_group_members.png" width="360" alt="Editing the members"><br><sub>Editing the members</sub></td></tr></table>

The group editor has:

- **Group Members:** a list of every admin. Selecting one adds them to the group,
  or removes them if they're already in it.
- **Rename Group:** type the new name in chat. Names can have up to 12 characters.
- **Group Color:** the color the group's name is shown in on formatted admin chat.
  Pick from the list of colors SAM knows (see [[Messages and Colors]]).
- **Ban Level** and **Immunity Level**, as for an admin.
- **Addons Permissions** and the core permissions, on the following pages.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_group_color.png" width="370" alt="Group colors: the list has every color SAM knows">

For example, a group with a ban level of 2 and an immunity of 50 gives both to its
members, even if their own levels are 0.

Creating a group asks for its name in chat. Pick **Cancel
Operation** to stop.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/admin_group_creation.png" width="498" alt="Creating a group: type the name in chat">

Deleting a group removes it for every member at once. Each member keeps their own
permissions and levels, and loses the group's.

## Admin Actions Log

Only Super Admins can open the log. A regular admin with the Admins Manager sees
option 7, but it is blocked. Pressing it shows *This option is currently blocked!*

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/regular_admins_manager.png" width="352" alt="A regular admin: option 7 is blocked"><br><sub>A regular admin: option 7 is blocked</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/hint_blocked.png" width="360" alt="Pressing 7"><br><sub>Pressing 7</sub></td></tr></table>

## Messages

| Message | When |
|---|---|
| *Bob is now an Admin!* | An admin was added. |
| *Alice removed from the admins list!* | An admin was removed. |
| *Moderators group deleted!* | A group was deleted. |
| *Admin Group Creation \| Operation Cancelled!* | Creating a group was cancelled. |
| *Action denied! Alice is immune to you.* | The target has equal or higher immunity. |

Every change made here is recorded in the [[Admin Action Log]] when logging is on.

See also: [[Admins and Permissions]] · [[Settings Manager]] · [[Console Commands]]
