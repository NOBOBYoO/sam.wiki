## Requirements

- A **Counter-Strike: Source** dedicated server (Windows or Linux).
- **EventScripts 2.1.1.379**, the last EventScripts release. SAM is written in
  Python 2.5, the version EventScripts embeds.

EventScripts is no longer maintained and its official downloads are gone. The
last Windows and Linux builds are mirrored on SAM's
**[releases page](https://github.com/NOBOBYoO/sam/releases)**.

## 1. Install EventScripts

1. Download **EventScripts 2.1.1.379** for your server's system (Windows or Linux)
   from the [releases page](https://github.com/NOBOBYoO/sam/releases).
2. Extract it into your server's `cstrike` folder. You should end up with the
   `cstrike/addons/eventscripts/` folder and the `mattie_eventscripts` plugin files
   (`.dll` on Windows, `.so` on Linux, plus `.vdf`) in `cstrike/addons/`.
3. Start the server and type `eventscripts_ver` in its console: it prints the
   EventScripts version when EventScripts is loaded.

## 2. Install SAM

1. Download **SAM-0.7.0.zip** from the
   [latest release](https://github.com/NOBOBYoO/sam/releases/latest).
2. Extract it into your server's `cstrike` folder. The zip already contains the
   `addons/eventscripts/sam/` folders, so it lands in the right place:

```
cstrike/
└── addons/
    └── eventscripts/
        └── sam/
            ├── sam.py              SAM's core
            ├── core/               menus, admins, settings, storage...
            ├── players_manager/    the four main modules
            ├── admins_manager/
            ├── settings_manager/
            └── addons/             Ban Manager, Mute & Gag, Player Reports...
```

3. Load SAM whenever the server starts by adding this line to
   `cstrike/cfg/autoexec.cfg`:

```
es_load sam
```

4. Restart the server, or run `es_load sam` in the server console.

## 3. Check that SAM loaded

The server console lists every module and addon as it loads:

```
[21:37:01][SAM] * Initializing Core Module
[21:37:01][SAM] * Loading Main Modules:
[21:37:01][SAM]  - Loaded Players Manager Module
[21:37:01][SAM]   * Loading Addons:
[21:37:01][SAM]    - Loaded Admins Chat
[21:37:01][SAM]    - Loaded Ban Manager
[21:37:01][SAM]    - Loaded Mute & Gag
[21:37:01][SAM]    - Loaded Player Reports
[21:37:01][SAM]    - Loaded Server Rules
[21:37:01][SAM]    - Loaded Teams Manager
[21:37:01][SAM]  - Loaded Addons Monitor Module
[21:37:01][SAM]  - Loaded Admins Manager Module
[21:37:01][SAM]  - Loaded Settings Manager Module
```

Players in the server see it in the chat:

<img src="https://raw.githubusercontent.com/wiki/NOBOBYoO/sam/images/chat_loaded.png" width="240" alt="SAM loaded, in the chat">

SAM also sets the public server variable `sam_version` (`0.7.0`), so server
browsers and tools can see it runs SAM.

The addons enabled out of the box are **Admins Chat**, **Ban Manager**,
**Mute & Gag**, **Player Reports**, **Server Rules** and **Teams Manager**.
Enable the others from the [[Addons Monitor]].

## 4. Become the first admin

Join your server and type **`!sam`** in the chat. SAM sees it has no admins yet
and starts the [[First Admin Setup]].

## Updating SAM

1. Unload SAM (`es_unload sam`) or stop the server.
2. Extract the new zip over the old files. Your data lives in `sam/settings/` and
   `sam/databases/`, which the zip doesn't contain, so it is kept.
3. Load SAM again.

> [!NOTE]
> **Updating from 0.6.0:** on the first load, player profiles and the ban history
> move from JSON files to SQLite (`databases/sql/sam.db`). The old files are kept,
> renamed to `*.json.migrated`. See [[Data and Storage]].

## Unloading

`es_unload sam` unloads every addon and module, saves all data, closes any SAM
menu players have open, and tells the players in the chat.

See also: [[First Admin Setup]] · [[FAQ and Troubleshooting]]
