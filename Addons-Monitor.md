SAM is made of addons. Each one adds a feature: the [[Ban Manager]], the
[[Mute and Gag]], the [[Teams Manager]] and so on. The Addons Monitor shows every
addon SAM found, and lets you turn them on and off, lock them, reload them and open
their settings, all while the server runs. It's option **2** on the home page.

**Permission:** `addons_monitor`.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/am_monitor.png" width="352" alt="The Addons Monitor: the first page of the list">

The list shows each addon, with `[loaded]` when it's running.

## An addon's screen

Select an addon to open its screen.

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/monitor_ban_manager.png" width="381" alt="The Ban Manager's screen">

- **Toggle Addon State:** `[enabled]` or `disabled`. Turning an addon off unloads it,
  and it stops until you turn it on again.
- **Toggle Lock State:** `[locked]` or `unlocked`. A locked addon can only be changed
  by a Super Admin. Everyone else who selects it is told:
  *Only super admins can manage locked addons!*

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/monitor_locked.png" width="381" alt="A locked addon: the lock is shown, and only Super Admins can change it">

- **Reload Addon:** unloads and loads the addon again, without restarting SAM. Use it
  after you edit the addon's files.
- **View Addon Settings:** opens the addon's section in the [[Settings Manager]].

The screen also shows the addon's name, version, author and a description.

## Dependencies

Some addons need others. High Ping Kicker and Join Leave Messages both need the
[[Ban Manager]], because they use its bans. SAM reads that
from the addon's metadata (`depends_on`).

Turning off an addon that others depend on asks first:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/disable_confirm.png" width="543" alt="Disabling the Ban Manager asks about its dependents">

Choose **Yes, disable all** to turn off the dependent addons too, or **No, cancel**
to keep everything running.

## Console

From the server console, the same things are available:

```
sam_addon list
sam_addon disable map_manager
sam_addon enable map_manager
sam_addon reload ban_manager
```

See [[Console Commands]].

## Adding your own addon

An addon is a folder in SAM's `addons/` folder, with a `.py` file and a `.json` file
of metadata. It appears in the list when SAM scans its addons folder, which happens as SAM loads. See
[[Writing an Addon]].

See also: [[Settings Manager]] · [[Admins and Permissions]] · [[Other Addons]]
