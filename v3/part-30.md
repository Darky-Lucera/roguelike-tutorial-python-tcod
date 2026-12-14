# Part 10d: Custom Keys

In **Part 10c** every key became a command, with its keys and a description, and the parts after it added more commands: the stairs, the character screen, and the bow. This part takes the next step: the player changes the keys with a small text file, without touching the code.

## What You Will Build

By the end of Part 10d, the player can write a small `keys.toml` file next to `main.py` to change any key, for example to move with `W`, `A`, `S`, `D`. The help screen from Part 10c shows the new keys, and the game warns about mistakes in the file instead of crashing.

## Learning goals

In this part we will:

- Read a TOML file with `tomllib`, and use it to change the keys
- Check a file written by the player, and warn about every mistake without stopping the game
- Change an object in place, so that every list holding it sees the change

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [The key file](#the-key-file). You can come back here at any time, even after you finish the tutorial, when you know the game from the inside and some of these ideas will mean more.

### Why let players change keys

Players come to a game with habits from other games, and with different keyboards. Since Part 10c, every action key is a command object that holds its keys; reading those keys from a file is a small step from there.

!!! info "Where key habits come from"
    The ADM-3A, a popular terminal in the late 1970s, had no separate arrow keys: it printed small arrows on the `H`, `J`, `K`, and `L` keys instead. The `vi` text editor was written on that terminal and used those letters to move the cursor. *Rogue* (1980) took the same keys from `vi`, and many roguelikes since then have kept them. They are still called "vi keys" today.

    Other games taught other habits. Players of 1980s home computers such as the ZX Spectrum learned `Q`, `A`, `O`, `P` (up, down, left, right), and first-person shooters made `W`, `A`, `S`, `D` the standard in the late 1990s.

    Many roguelike players still move with the vi keys, and others prefer the numpad, or `W`, `A`, `S`, `D`. Keyboards also differ: on a French keyboard, `W` and `A` are not where an English player expects them. A roguelike that lets players change keys is easier to play for all of them.

### A file written by the player

A key file is written by the player, not by us. It can be missing, it can have a typo, or it can give the same key to two commands. None of these should stop the game: the player should still be able to play, and to see what went wrong.

So the rules are:

- **No file**: use the default keys. Most players never write one.
- **A file that cannot be read**: warn, and use the default keys.
- **A bad entry** (an unknown command or key name): warn, ignore that entry, and keep reading the rest.
- **Two commands with the same key**: warn. The game still runs, but only one of the two commands will ever see that key.

The warnings go to the terminal through `logging`, as the save errors did in Part 10b.

---

## The key file

Here is the file a player who prefers `W`, `A`, `S`, `D` might write. It also adds `Q`, `E`, `Z`, and `X` for the diagonals, which a laptop with no numpad does not have by default (Part 8b removed the vi keys). It lists every command, so it also shows every name the file accepts:

```toml
[keys]
# Movement: W, A, S, D, with Q, E, Z, X for the diagonals
move_up         = ["W", "UP", "KP_8"]
move_down       = ["S", "DOWN", "KP_2"]
move_left       = ["A", "LEFT", "KP_4"]
move_right      = ["D", "RIGHT", "KP_6"]
move_up_left    = ["Q", "KP_7"]
move_up_right   = ["E", "KP_9"]
move_down_left  = ["Z", "KP_1"]
move_down_right = ["X", "KP_3"]
wait            = ["PERIOD", "KP_5", "CLEAR"]

# Actions (D and S move now, so drop and the character screen need other keys)
pickup          = ["G"]
inventory       = ["I"]
drop            = ["V"]
fire            = ["SPACE"]
aim             = ["TAB"]
stairs          = ["RETURN", "KP_ENTER"]
character       = ["F2"]
help            = ["F1"]
main_menu       = ["ESCAPE"]
log_scroll_up   = ["PAGEUP"]
log_scroll_down = ["PAGEDOWN"]

# Main menu, inventory, and targeting
new_game        = ["N"]
continue        = ["C"]
quit            = ["ESCAPE"]
select          = ["RETURN", "KP_ENTER"]
exit            = ["ESCAPE"]
```

This format is **TOML**, the same one as the `pyproject.toml` file that uv created in Part 0. Lines that start with `#` are comments. Each line gives a command a list of keys, and that list replaces the default keys: that is why the example writes the arrow keys and the numpad keys again, so they keep working. A command that is not in the file keeps its default keys, so a real file only needs the lines it changes.

Key names are the names of `tcod.event.KeySym` members: letters (`"Q"`), digits (`"N1"` for the `1` key), and names such as `"UP"`, `"KP_8"`, `"COMMA"`, `"PERIOD"`, `"F1"`, or `"ESCAPE"`. For most keys that are not printable characters, they are the same names that the help screen shows. The exceptions are the keys that `_SPECIAL_KEY_NAMES` renames: the help shows names such as `Esc`, `Space`, or `Tab`, but the file needs `"ESCAPE"`, `"SPACE"`, or `"TAB"`.

Only commands can change. The zoom keys of Part 12e and the `Shift` and `Ctrl` modifiers of the targeting cursor are not `Command` objects, so the file does not touch them.

!!! note "If you did Part 12d Exercise 2"
    `LOOK` uses `X` by default, and the example gives `X` to `move_down_right`. Add a line such as `look = ["F3"]` to your file, or the game warns that the two commands share a key.

### Where the file lives

The key file sits in the project root, next to `main.py`: the first place a player looks. It does not go in `savegames/`, because it is not data the game writes; it is a setting the player writes. Add its path to `game/data/config.py`, after the other paths:

```diff
 MORGUE_DIR = SAVE_DIR / "morgue"
+KEYS_PATH  = _ROOT / "keys.toml"
```

The game only reads this file and never writes it. If it does not exist, nothing happens.

### Names for the commands

The file uses names such as `move_up` and `pickup`. The game needs a table from those names to the commands. It also needs the list of every command that works during play, to find two of them that share a key. `HELP_SECTIONS` already groups exactly those commands, so the list flattens it. Add both to `game/data/keys.py`, after `WINDOW_HELP`:

```python
# Commands active during play: no two of them may share a key
GAME_COMMANDS = [command for commands in HELP_SECTIONS.values() for command in commands]

# The name each command has in the key file
COMMANDS = {
    "move_up":         MOVE_UP,
    "move_down":       MOVE_DOWN,
    "move_left":       MOVE_LEFT,
    "move_right":      MOVE_RIGHT,
    "move_up_left":    MOVE_UP_LEFT,
    "move_up_right":   MOVE_UP_RIGHT,
    "move_down_left":  MOVE_DOWN_LEFT,
    "move_down_right": MOVE_DOWN_RIGHT,
    "wait":            WAIT,
    "pickup":          PICKUP,
    "inventory":       INVENTORY,
    "drop":            DROP,
    "fire":            FIRE,
    "aim":             AIM,
    "stairs":          STAIRS,
    "character":       CHARACTER,
    "help":            HELP,
    "main_menu":       MAIN_MENU,
    "log_scroll_up":   LOG_SCROLL_UP,
    "log_scroll_down": LOG_SCROLL_DOWN,
    "new_game":        NEW_GAME,
    "continue":        CONTINUE,
    "quit":            QUIT,
    "select":          SELECT,
    "exit":            EXIT,
}
```

!!! note "If you skipped Part 7 Exercise 2"
    You have no `LOG_SCROLL_*` commands. Omit their two lines from `COMMANDS` here, and from the example key file.

!!! note "If you did Part 12d Exercise 2"
    Add `LOOK` to the table, after `CHARACTER`: `"look": LOOK,`.

The names in this table are a promise to the player. Once someone has written a key file, renaming `pickup` here would silently break it, in the same way that renaming a field breaks an old save (Part 10b, Exercise 1). The Python names can change freely; these strings should not.

### Read the file

Reading the file needs three more imports at the top of `game/data/keys.py`, and a logger:

```diff
 from __future__ import annotations
 
+import logging
+import tomllib
 from dataclasses import dataclass
+from pathlib import Path
 
 import tcod.event
+
+logger = logging.getLogger(__name__)
```

`tomllib` is the standard library's TOML reader. It only reads TOML, it cannot write it, and that is all we need.

Add `load_bindings()` at the end of the file:

```python
def load_bindings(path: Path) -> None:
    """Replace the default keys with the ones in a TOML file, if the file exists."""
    if not path.exists():
        return

    try:
        text = path.read_text(encoding="utf-8-sig", errors="replace")
        data = tomllib.loads(text)

    except (OSError, tomllib.TOMLDecodeError) as ex:
        logger.warning("Could not read %s, using the default keys: %s", path, ex)
        return

    for name in data:
        if name != "keys":
            logger.warning("%s: %r is not inside [keys], ignored.", path, name)

    bindings = data.get("keys", {})
    if not isinstance(bindings, dict):
        logger.warning("%s: [keys] must be a table, using the default keys.", path)
        return

    for name, key_names in bindings.items():
        command = COMMANDS.get(name)
        if command is None:
            logger.warning("%s: unknown command %r, ignored.", path, name)
            continue

        syms = _parse_keys(key_names)
        if syms is None:
            logger.warning("%s: bad keys for %r, keeping %s.", path, name, command.label)
            continue

        command.syms = syms

    _warn_about_shared_keys(path)
```

It follows the rules from the Background section, one check at a time:

- No file: return, and the default keys stay.
- We read the file as text ourselves and give it to `tomllib.loads()`, because a file written by hand is not always clean UTF-8. `"utf-8-sig"` skips the BOM that some editors write, and `errors="replace"` replaces the bytes that are not UTF-8, as for the graveyard file of Part 12c (Exercise 1). Without `"utf-8-sig"`, `tomllib` would reject the BOM as a syntax error in line 1. A replaced byte does no harm in a comment; in a key name, `_parse_keys()` rejects it like any other bad name.

    If the file still cannot be read, or is not valid TOML, we warn and stop. Here we catch only those two errors, not every `Exception`, because they are the only ones a bad file can cause.
- `data` is a plain dictionary. The `[keys]` table becomes `data["keys"]`. Anything else in the file gets a warning: with a typo in the header, like `[key]`, every key would stay unchanged and the player would not know why.
- A player could also write `keys = 3`, so we check that `data["keys"]` really is a dictionary.
- Each entry is checked on its own. An unknown command or a bad key list skips that entry only; the others still apply.

The line that does the real work is `command.syms = syms`. It changes the list **inside** the existing command object; it does not create a new command. That matters: `HELP_SECTIONS`, `MOVES`, and `COMMANDS` all hold references to the same objects, so they all see the new keys at once. If we created a new `Command` and assigned it to `keys.PICKUP`, those lists would still point to the old object with the old keys.

The warnings use `%s` placeholders instead of f-strings. `logging` fills them only if the message is shown, and pylint warns about f-strings in log calls for that reason.

Two small helpers complete the loader. Add them below `load_bindings()`:

```python
def _parse_keys(key_names: object) -> list[tcod.event.KeySym] | None:
    if not isinstance(key_names, list) or not key_names:
        return None

    syms = []
    for key_name in key_names:
        if not isinstance(key_name, str):
            return None

        try:
            syms.append(tcod.event.KeySym[key_name.upper()])

        except KeyError:
            return None

    return syms
```

`_parse_keys()` turns `["Q", "KP_7"]` into a list of `KeySym` values, or returns `None` if anything is wrong. The value comes from a file, so its type is `object`: it could be a list, a number, or a string, and each `isinstance` check narrows it. An empty list is rejected too; a command with no keys could never be used.

`tcod.event.KeySym[name]` looks up an enum member by its name, so `KeySym["UP"]` is `KeySym.UP`. An unknown name raises `KeyError`. The `.upper()` lets the player write `"q"` or `"comma"`.

```python
def _warn_about_shared_keys(path: Path) -> None:
    owners: dict[tcod.event.KeySym, Command] = {}
    for command in GAME_COMMANDS:
        for sym in command.syms:
            owner = owners.setdefault(sym, command)
            if owner is not command:
                logger.warning(
                    "%s: %s is used by both %r and %r.",
                    path, key_label(sym), owner.description, command.description,
                )
```

`_warn_about_shared_keys()` finds two in-game commands with the same key. `owners` remembers which command used each key first. `setdefault(sym, command)` stores `command` if the key is new, and returns whatever is stored: if that is a different command, the key is shared.

It checks `GAME_COMMANDS` only. `Esc` belongs to `MAIN_MENU` during play, and to `QUIT` and `EXIT` on other screens; those are different contexts, so sharing a key between them is fine. This works because every screen reads only its own keys: the message log, for example, scrolls only during play. Inside one screen a clash is still possible, and nothing warns about it: the inventory selects items with letters (and with numbers from Part 13b), and it checks `exit` first. So do not give `exit` a letter or a number.

### Load the keys at startup

The keys must be loaded once, before the first screen appears. `main.py` already imports `keys` for the zoom keys of Part 12e, so only one line is new. Call `load_bindings()` at the start of `main()`:

```diff
 def main() -> None:
+    keys.load_bindings(config.KEYS_PATH)
     state: BaseGameState = MainMenuState()
```

!!! tip "Run it now"
    Create the file `keys.toml` next to `main.py` with the example from [The key file](#the-key-file), and run `uv run main.py`. Start a game: `W`, `A`, `S`, `D` and `Q`, `E`, `Z`, `X` should move the player, `V` should drop an item, `F2` should open the character screen, and the arrow keys and the numpad should still work. Press `F1`: the help screen should show the new keys.

    Then break the file on purpose, one mistake at a time, and run the game after each one: write `pikup` instead of `pickup`, write `"KEY_Q"` instead of `"Q"`, give `drop` the key `"G"`, and finally delete the closing `]` of a line. Each time, the game should start and print a warning in the terminal that says what is wrong. It is a good habit to test what happens with a bad file, because players will write one sooner or later.

    Delete `keys.toml` when you are done if you want the default keys back.

---

## Complete file listing for Part 10d

`game/data/keys.py` is the only file with real work in this part. Open the box below to compare your file with the complete version (the lines marked with an exercise, and the item and equipment keys of Parts 8b, 9a, 9b, 13a and 13e, come from exercises; skip the ones you did not do).

??? example "Complete game/data/keys.py"

    ```python
    from __future__ import annotations

    import logging
    import tomllib
    from dataclasses import dataclass
    from pathlib import Path

    import tcod.event

    logger = logging.getLogger(__name__)

    _SPECIAL_KEY_NAMES = {
        tcod.event.KeySym.ESCAPE: "Esc",
        tcod.event.KeySym.SPACE:  "Space",
        tcod.event.KeySym.TAB:    "Tab",
    }

    def key_label(sym: tcod.event.KeySym) -> str:
        v    = int(sym)
        name = _SPECIAL_KEY_NAMES.get(sym) or (chr(v).upper() if 32 <= v <= 126 else sym.name)
        return f"[ {name} ]"


    @dataclass(eq=False)
    class Command:
        """An action the player triggers with one or more keys."""

        syms:        list[tcod.event.KeySym]
        description: str

        def __contains__(self, sym: tcod.event.KeySym) -> bool:
            return sym in self.syms

        @property
        def label(self) -> str:
            return " ".join(key_label(sym) for sym in self.syms)


    # Movement (also moves the targeting cursor)
    MOVE_UP         = Command([tcod.event.KeySym.UP,    tcod.event.KeySym.KP_8], "Move up")
    MOVE_DOWN       = Command([tcod.event.KeySym.DOWN,  tcod.event.KeySym.KP_2], "Move down")
    MOVE_LEFT       = Command([tcod.event.KeySym.LEFT,  tcod.event.KeySym.KP_4], "Move left")
    MOVE_RIGHT      = Command([tcod.event.KeySym.RIGHT, tcod.event.KeySym.KP_6], "Move right")
    MOVE_UP_LEFT    = Command([tcod.event.KeySym.KP_7], "Move up and left")
    MOVE_UP_RIGHT   = Command([tcod.event.KeySym.KP_9], "Move up and right")
    MOVE_DOWN_LEFT  = Command([tcod.event.KeySym.KP_1], "Move down and left")
    MOVE_DOWN_RIGHT = Command([tcod.event.KeySym.KP_3], "Move down and right")

    MOVES = [
        (MOVE_UP,         ( 0, -1)),
        (MOVE_DOWN,       ( 0,  1)),
        (MOVE_LEFT,       (-1,  0)),
        (MOVE_RIGHT,      ( 1,  0)),
        (MOVE_UP_LEFT,    (-1, -1)),
        (MOVE_UP_RIGHT,   ( 1, -1)),
        (MOVE_DOWN_LEFT,  (-1,  1)),
        (MOVE_DOWN_RIGHT, ( 1,  1)),
    ]

    def move_direction(sym: tcod.event.KeySym) -> tuple[int, int] | None:
        for command, direction in MOVES:
            if sym in command:
                return direction

        return None

    WAIT = Command(
        [tcod.event.KeySym.PERIOD, tcod.event.KeySym.KP_5, tcod.event.KeySym.CLEAR],
        "Wait a turn",
    )

    # In game
    PICKUP    = Command([tcod.event.KeySym.G],      "Pick up an item")
    INVENTORY = Command([tcod.event.KeySym.I],      "Use an item")
    DROP      = Command([tcod.event.KeySym.D],      "Drop an item")
    FIRE      = Command([tcod.event.KeySym.SPACE],  "Shoot the nearest enemy")
    AIM       = Command([tcod.event.KeySym.TAB],    "Aim and shoot")
    STAIRS    = Command([tcod.event.KeySym.RETURN, tcod.event.KeySym.KP_ENTER], "Take the stairs")
    LOOK      = Command([tcod.event.KeySym.X],      "Look around")  # Part-12d. Exercise 2: Look mode
    CHARACTER = Command([tcod.event.KeySym.S],      "Show your stats")
    HELP      = Command([tcod.event.KeySym.F1],     "Show this help")
    MAIN_MENU = Command([tcod.event.KeySym.ESCAPE], "Save and return to the menu")

    # Part-7. Exercise 2: Scroll the message panel
    LOG_SCROLL_UP   = Command([tcod.event.KeySym.PAGEUP],   "Scroll the message log up")
    LOG_SCROLL_DOWN = Command([tcod.event.KeySym.PAGEDOWN], "Scroll the message log down")

    # Menus and targeting
    NEW_GAME = Command([tcod.event.KeySym.N],      "Play a new game")
    CONTINUE = Command([tcod.event.KeySym.C],      "Continue last game")
    QUIT     = Command([tcod.event.KeySym.ESCAPE], "Quit")
    SELECT   = Command([tcod.event.KeySym.RETURN, tcod.event.KeySym.KP_ENTER], "Confirm the target")
    EXIT     = Command([tcod.event.KeySym.ESCAPE], "Close the menu or cancel targeting")

    # Modifiers are not keys: they change what another key does
    CURSOR_FAST   = tcod.event.Modifier.LSHIFT | tcod.event.Modifier.RSHIFT  # x5
    CURSOR_FASTER = tcod.event.Modifier.LCTRL  | tcod.event.Modifier.RCTRL   # x10

    # Window zoom: Ctrl and one of these keys, on every screen
    ZOOM_MODIFIER = tcod.event.Modifier.LCTRL | tcod.event.Modifier.RCTRL
    ZOOM_IN  = (tcod.event.KeySym.PLUS, tcod.event.KeySym.EQUALS, tcod.event.KeySym.KP_PLUS)
    ZOOM_OUT = (tcod.event.KeySym.MINUS, tcod.event.KeySym.KP_MINUS)
    ZOOM_RESET = (tcod.event.KeySym.N0, tcod.event.KeySym.KP_0)  # Part-12e. Exercise 2: Reset the zoom

    HELP_SECTIONS = {
        "Movement": [
            MOVE_UP, MOVE_DOWN, MOVE_LEFT, MOVE_RIGHT,
            MOVE_UP_LEFT, MOVE_UP_RIGHT, MOVE_DOWN_LEFT, MOVE_DOWN_RIGHT,
            WAIT,
        ],
        "Actions":     [PICKUP, INVENTORY, DROP, FIRE, AIM, STAIRS, LOOK, CHARACTER, HELP, MAIN_MENU],
        "Message log": [LOG_SCROLL_UP, LOG_SCROLL_DOWN],
    }

    TARGETING_HELP = [SELECT, EXIT]

    TARGETING_MODIFIERS = [
        ("[ Shift ] + move", "Move the cursor 5 tiles"),
        ("[ Ctrl ] + move",  "Move the cursor 10 tiles"),
    ]

    WINDOW_HELP = [
        ("[ Ctrl ] + [ + ]", "Zoom in"),
        ("[ Ctrl ] + [ - ]", "Zoom out"),
        ("[ Ctrl ] + [ 0 ]", "Reset the zoom"),  # Part-12e. Exercise 2: Reset the zoom
    ]

    # Commands active during play: no two of them may share a key
    GAME_COMMANDS = [command for commands in HELP_SECTIONS.values() for command in commands]

    # The name each command has in the key file
    COMMANDS = {
        "move_up":         MOVE_UP,
        "move_down":       MOVE_DOWN,
        "move_left":       MOVE_LEFT,
        "move_right":      MOVE_RIGHT,
        "move_up_left":    MOVE_UP_LEFT,
        "move_up_right":   MOVE_UP_RIGHT,
        "move_down_left":  MOVE_DOWN_LEFT,
        "move_down_right": MOVE_DOWN_RIGHT,
        "wait":            WAIT,
        "pickup":          PICKUP,
        "inventory":       INVENTORY,
        "drop":            DROP,
        "fire":            FIRE,
        "aim":             AIM,
        "stairs":          STAIRS,
        "look":            LOOK,  # Part-12d. Exercise 2: Look mode
        "character":       CHARACTER,
        "help":            HELP,
        "main_menu":       MAIN_MENU,
        "log_scroll_up":   LOG_SCROLL_UP,
        "log_scroll_down": LOG_SCROLL_DOWN,
        "new_game":        NEW_GAME,
        "continue":        CONTINUE,
        "quit":            QUIT,
        "select":          SELECT,
        "exit":            EXIT,
    }

    # Part-8b. Exercise 4: Item hotkey constants and key_label
    HEALTH_POTION    = tcod.event.KeySym.H
    BACKPACK_SCROLL  = tcod.event.KeySym.B
    CONFUSION_SCROLL = tcod.event.KeySym.C
    FIREBALL_SCROLL  = tcod.event.KeySym.F
    LIGHTNING_SCROLL = tcod.event.KeySym.L
    MAPPING_SCROLL   = tcod.event.KeySym.M  # Part-9b. Exercise 1: Scroll of mapping
    DRAIN_SCROLL     = tcod.event.KeySym.R  # Part-9b. Exercise 2: Drain scroll
    TELEPORT_SCROLL  = tcod.event.KeySym.T  # Part-9b. Exercise 3: Teleport scroll

    # Part-13a: equipment keys are numbers; weapons 1-5, armor 6-0.
    DAGGER        = tcod.event.KeySym.N1
    SWORD         = tcod.event.KeySym.N2
    BOW           = tcod.event.KeySym.N3
    LEATHER_ARMOR = tcod.event.KeySym.N6
    CHAIN_MAIL    = tcod.event.KeySym.N7


    def load_bindings(path: Path) -> None:
        """Replace the default keys with the ones in a TOML file, if the file exists."""
        if not path.exists():
            return

        try:
            text = path.read_text(encoding="utf-8-sig", errors="replace")
            data = tomllib.loads(text)

        except (OSError, tomllib.TOMLDecodeError) as ex:
            logger.warning("Could not read %s, using the default keys: %s", path, ex)
            return

        for name in data:
            if name != "keys":
                logger.warning("%s: %r is not inside [keys], ignored.", path, name)

        bindings = data.get("keys", {})
        if not isinstance(bindings, dict):
            logger.warning("%s: [keys] must be a table, using the default keys.", path)
            return

        for name, key_names in bindings.items():
            command = COMMANDS.get(name)
            if command is None:
                logger.warning("%s: unknown command %r, ignored.", path, name)
                continue

            syms = _parse_keys(key_names)
            if syms is None:
                logger.warning("%s: bad keys for %r, keeping %s.", path, name, command.label)
                continue

            command.syms = syms

        _warn_about_shared_keys(path)


    def _parse_keys(key_names: object) -> list[tcod.event.KeySym] | None:
        if not isinstance(key_names, list) or not key_names:
            return None

        syms = []
        for key_name in key_names:
            if not isinstance(key_name, str):
                return None

            try:
                syms.append(tcod.event.KeySym[key_name.upper()])

            except KeyError:
                return None

        return syms


    def _warn_about_shared_keys(path: Path) -> None:
        owners: dict[tcod.event.KeySym, Command] = {}
        for command in GAME_COMMANDS:
            for sym in command.syms:
                owner = owners.setdefault(sym, command)
                if owner is not command:
                    logger.warning(
                        "%s: %s is used by both %r and %r.",
                        path, key_label(sym), owner.description, command.description,
                    )
    ```

The other changes:

**`game/data/config.py`**: `KEYS_PATH`

**`main.py`**: loads the key file before the first screen

---

## Testing Part 10d

Run the game with `uv run main.py` (or `python main.py`):

- [ ] Without a `keys.toml` file, the game plays exactly as before this part
- [ ] With a `keys.toml` file next to `main.py`, the new keys work, and the help screen shows them
- [ ] A command that is not in the file keeps its default keys
- [ ] With `quit = ["Q"]`, `Q` quits from the game-over screen, and its hint says `Press [ Q ] to quit`
- [ ] A bad key file prints a warning in the terminal, and the game still starts
- [ ] Two in-game commands with the same key print a warning

---

## Summary

The player can now change every key without touching the code, and a mistake in the file never stops the game.

Key additions:

- **Key file**: `load_bindings()` reads `keys.toml` with `tomllib` and changes the keys inside the existing commands, so the help screen, `MOVES`, and every key check see the new keys at once
- **Command names**: `COMMANDS` maps the names used in the file to the commands; those names are a promise to the player and should not change
- **Checks**: a missing file simply means the default keys; a broken file, an unknown command, a bad key name, and a shared key each give a warning, and the default keys stay where nothing valid replaces them

**File structure**:

```text
main.py                         ← modified
keys.toml                       ← optional, written by the player
game/
├── __init__.py
├── actions.py
├── animations.py
├── camera.py
├── engine.py
├── exceptions.py
├── game_world.py
├── hud.py
├── game_states.py
├── message_log.py
├── morgue.py
├── run_stats.py
├── setup_game.py
├── data/
│   ├── __init__.py
│   ├── colors.py
│   ├── config.py               ← modified
│   ├── keys.py                 ← modified
│   └── sprites.py
├── entities/
│   ├── __init__.py
│   ├── entity.py
│   ├── factories.py
│   ├── render_order.py
│   ├── equipment_type.py
│   └── components/
│       ├── __init__.py
│       ├── ai.py
│       ├── base_component.py
│       ├── consumable.py
│       ├── equipment.py
│       ├── equippable.py
│       ├── fighter.py
│       ├── inventory.py
│       └── level.py
└── map/
    ├── __init__.py
    ├── game_map.py
    ├── tile_types.py
    └── map_generator.py
```

---

## Exercises

The next parts assume you did these exercises. Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in, and when a later part builds on an exercise, it points out the code that comes from it.

1. **Shared keys on the other screens**:

    `_warn_about_shared_keys()` only checks the commands used during play. But a key file can also break the targeting cursor: give `move_up` the key `RETURN`, and `Enter` moves the cursor up instead of confirming the target, because `SelectIndexState` checks movement first. Extend the check so it also covers the targeting screen: the eight movement commands, `SELECT`, and `EXIT`.

    ??? note "Reference implementation"
        Give `_warn_about_shared_keys()` the list of commands to check, and call it once per screen. In `game/data/keys.py`:

        ```python
        # Part-10d. Exercise 1: Shared keys on the other screens
        TARGETING_COMMANDS = [command for command, _ in MOVES] + [SELECT, EXIT]
        ```

        ```diff
        -def _warn_about_shared_keys(path: Path) -> None:
        +def _warn_about_shared_keys(path: Path, commands: list[Command]) -> None:
             owners: dict[tcod.event.KeySym, Command] = {}
        -    for command in GAME_COMMANDS:
        +    for command in commands:
        ```

        And at the end of `load_bindings()`:

        ```diff
        -    _warn_about_shared_keys(path)
        +    _warn_about_shared_keys(path, GAME_COMMANDS)
        +    _warn_about_shared_keys(path, TARGETING_COMMANDS)
        ```
