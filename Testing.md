SAM has a test suite that runs on a simulated server. The tests use SAM's real code and the EventScripts libraries, so they check what SAM really does: menus, commands, chat, admin rules and penalties. They run without a game server.

## Running the tests

The tests are in SAM's `tests` folder. Run them with Python 2.5, the version EventScripts embeds:

```
C:\Python25\python.exe run_tests.py
C:\Python25\python.exe run_tests.py mute_gag
C:\Python25\python.exe run_tests.py -v
```

With no name, every test file runs. A name runs only the test files whose name contains it, such as `mute_gag`. `-v` prints each test as it runs.

## What is tested

| File | Covers |
|---|---|
| `test_core.py` | Loading, the home page, the First Admin Setup, chat and map changes. |
| `test_action_log.py` | The [[Admin Action Log]]. |
| `test_ban_manager.py` | The [[Ban Manager]] and the [[High Ping Kicker]]. |
| `test_console.py` | The [[Console Commands]]. |
| `test_mute_gag.py` | [[Mute and Gag]]. |
| `test_player_reports.py` | [[Player Reports]]. |
| `test_players_manager.py` | The [[Players Manager]] and its penalties. |
| `test_storage.py` | The SQLite storage of profiles and ban logs, and the move from the old JSON ban logs. See [[Data and Storage]]. |
| `test_teams_admins.py` | The [[Teams Manager]] addon and the [[Admins Manager]] module. |

## The simulated server

The harness in `tests/harness/` stands in for the game. It has players, teams, chat, menus, hints and the console. A test starts a server, connects players, makes them type and press keys, and then checks what they were sent.

Here is an excerpt from the real Mute & Gag test, trimmed:

```python
class MuteGagTests(SAMTestCase):

    def setUp(self):
        SAMTestCase.setUp(self)
        server = self.server
        self.mg = server.addon('mute_gag')
        self.admin = server.connect('Admin', super_admin=True)
        self.alice = server.connect('Alice')
        self.bob = server.connect('Bob')
        self.bob_steamid = server.player(self.bob)['steamid']

    def hears(self, listener, speaker):
        return self.server.es_C.engine_can_hear(listener, speaker)

    def test_mute_and_expire(self):
        server = self.server
        server.say(self.admin, '!mute Bob 5')
        self.failIf(self.hears(self.alice, self.bob))
        self.assertSaw(self.bob, 'You have been muted for 5 Minutes')
        server.advance(5 * 60 + 1)
        self.assert_(self.hears(self.alice, self.bob))
        self.failIf(self.mg.is_muted(self.bob_steamid))
```

The main harness calls are:

| Call | What it does |
|---|---|
| `TestServer.start(load_sam=True)` | Starts the simulated server, with SAM loaded. |
| `server.connect(name, ...)` | Adds a player. `admin=True` or `super_admin=True` makes them an admin. |
| `server.make_admin(userid, super_admin=True)` | Makes an existing player an admin. |
| `server.say(userid, text)` | Types in the chat. |
| `server.press(userid, key)` | Presses a key in a menu. |
| `server.menu(userid)` and `server.options(userid)` | What the player's menu shows. |
| `server.choose(userid, text)` | Picks the menu option with that text. |
| `server.messages(userid, kind)` | What the player was sent. `kind` is `hud`, `chat` and so on. |
| `server.fire(event, **variables)` | Fires a game event, such as a player death. |
| `server.advance(seconds)` | Moves the clock on, for timed penalties and bans. |
| `server.console_output()` | What the console printed. |
| `server.errors()` | Any errors SAM raised. A passing test has none. |

In a test, `self.assertSaw(userid, text)` checks that a player was sent text containing `text`, and `assertNotSaw` checks the opposite. `assertMenu` and `assertNoMenu` check whether a menu is open.

## Writing a test

Add a method to the test file for the area you changed, or create a new `test_*.py` file that subclasses `SAMTestCase`. Each test should start from a fresh server, so tests don't depend on each other.

See also: [[Writing an Addon]] · [[API Reference]]
