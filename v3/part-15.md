# Part 15: Controls

In **Part 14** the game learned to save and load. This part is about something the player touches on every turn: the keys. We turn them into data and show them on a help screen. Near the end of the tutorial, Part 28 lets the player change them without touching the code.

## What You Will Build

By the end of Part 15, pressing `F1` during play opens a help screen that lists every key used during play, grouped by what it does. The list is built from the key definitions themselves, so it never becomes outdated.

## Learning goals

In this part we will:

- Turn every key binding into a `Command` object that holds its keys and a description
- Write a small class with `@dataclass`, and make `in` work on it with `__contains__`
- Turn the movement keys into eight commands, one per direction
- Build a help screen from the commands, and open it with `F1`
- Show the help key in a corner of the screen, so the player knows the help exists

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [The Command class](#the-command-class). You can come back here at any time, even after you finish the tutorial, when you know the game from the inside and some of these ideas will mean more.

### Keys are data, not code

Since Part 5, every key lives in `game/data/keys.py`: `KEY_PICKUP`, `KEY_INVENTORY`, `MOVE_KEYS`, and so on. That was already a good step. The code says `keys.KEY_PICKUP`, not `tcod.event.KeySym.G`, so changing a key means changing one line.

But one piece of information is still missing: **what the key does**, in words a player can read. Today it lives in two places:

- In the main menu, written by hand next to the key: `(keys.KEY_NEW_GAME, "Play a new game", True)`.
- Nowhere, for the keys used in play. A new player has to guess that `G` picks up an item.

A help screen needs both things together: the key and its description. If they live in different files, sooner or later someone adds a key and forgets the description, and the help screen lies. The fix is to keep them in one object, a **command**: the keys that trigger it, plus a description. The menu and the help screen both read from it, and adding a key without a description becomes impossible.

Once keys are data, one more step is cheap: reading that data from a file. That is how most games let players change their keys, and it is what Part 28 does, near the end of the tutorial.

### One key, several meanings

The same key can do different things on different screens. `Esc` saves and returns to the menu during play, quits the game from the main menu, and closes the inventory. `C` continues the last game in the menu, and with Part 10 Exercises 3 and 4 it is the confusion scroll's key during play.

So a description belongs to a key **in a context**, not to the key alone. Two decisions follow from this:

- `Esc` becomes three different commands: `MAIN_MENU` ("Save and return to the menu") during play, `QUIT` ("Quit") in the main menu, and `EXIT` ("Close the menu or cancel targeting") in the inventory and the targeting cursor. All three use `Esc` by default, and in Part 28 the player can change each one separately.
- The help screen covers play only. The main menu and the inventory already show their keys on screen, next to each option.

Two kinds of key constants stay as they are, and they are not commands:

- **Modifiers.** `CURSOR_FAST` and `CURSOR_FASTER` are not keys: they are flags (Shift, Ctrl) that change what another key does, and the code tests them with `event.mod & keys.CURSOR_FAST`, not with the pressed key. The help screen still lists them, as their own lines.
- **Item keys.** Part 10 Exercise 4 gives each item kind a key (`HEALTH_POTION`, `FIREBALL_SCROLL`, ...), and Part 23 does the same for weapons and armor ([Part 24](part-24.md#two-kinds-of-keys) explains why gear uses numbers and the rest uses letters). These keys belong to an item, not to an action. The item already has a name, the inventory already shows each key next to its item, and there can be many of them: listing them all would turn the help screen into a second inventory.

---

## The Command class

A command holds a list of keys and a description. Python has a short way to write a class whose main job is to hold a few values: a **dataclass**.

Replace the imports and `key_label()` at the top of `game/data/keys.py` with this:

```python
from __future__ import annotations

from dataclasses import dataclass

import tcod.event

_SPECIAL_KEY_NAMES = {
    tcod.event.KeySym.ESCAPE: "Esc",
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
```

`key_label` is the same function as in Part 13. `Command` is new, and it has five parts worth a closer look.

**`@dataclass`** writes the `__init__` method for us from the two annotated fields. `Command([tcod.event.KeySym.G], "Pick up an item")` sets `self.syms` and `self.description`, as if we had written that `__init__` by hand.

!!! tip "What `@dataclass` writes for you"
    `@dataclass` comes from the standard library module `dataclasses`. It reads the annotated class attributes (`syms: list[...]`, `description: str`) and generates the repetitive methods from them: `__init__`, a readable `__repr__` (`Command(syms=[tcod.event.KeySym.G], description='Pick up an item')`), and by default `__eq__`.

    It fits classes that are mostly data. A class with real behavior and a long `__init__`, like `Engine` or `Fighter`, gains little from it.

**`syms` is always a list**, even when a command has one key. That way every check looks the same, whether the command has one key or three. The order matters too: the label shows the keys in the order they were written.

**`__contains__`** is the method Python calls for the `in` operator. With it, `key in keys.PICKUP` asks the command "is this one of your keys?". Every key check in the game will use that form.

**`eq=False`** keeps the default Python rule for `==`: two commands are equal only if they are the same object. Without it, `@dataclass` would generate an `__eq__` that compares fields, so two different commands with the same keys and description would count as equal. Each command here is a separate action, so identity is what we want.

Finally, **`label`** builds the text shown to the player, such as `[ . ] [ KP_5 ] [ CLEAR ]`, from the current keys. It is a property, not a stored field, so it is always up to date when the keys change.

!!! note "If you completed Part 10 Exercise 4"
    Your `keys.py` also has the item key constants (`HEALTH_POTION`, `FIREBALL_SCROLL`, ...). Keep them at the end of the file as they are: item keys are not commands (see the Background section).

### Movement as eight commands

`MOVE_KEYS` was a dictionary from a key to a direction. To let the player change each direction, every direction becomes its own command. Delete `MOVE_KEYS` and `WAIT_KEYS`, and add this below the `Command` class:

```python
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
```

The keys are the same twelve that `MOVE_KEYS` had, now grouped by direction. `MOVES` pairs each command with its `(dx, dy)`, and `move_direction()` answers the question the game asks on every key press: "does this key move, and where to?". It returns `None` for any other key.

`WAIT` replaces `WAIT_KEYS`, with the same three keys.

### The other commands

Delete the remaining key constants: `KEY_QUIT_GAME`, `KEY_PICKUP`, `KEY_INVENTORY`, `KEY_DROP`, `KEY_EXIT`, `KEY_SELECT`, `KEY_NEW_GAME`, `KEY_CONTINUE`, the two `LOG_SCROLL_*` constants, and `CURSOR_FAST` and `CURSOR_FASTER`. Add these below `move_direction()` instead:

```python
# In game
PICKUP    = Command([tcod.event.KeySym.G],      "Pick up an item")
INVENTORY = Command([tcod.event.KeySym.I],      "Use an item")
DROP      = Command([tcod.event.KeySym.D],      "Drop an item")
MAIN_MENU = Command([tcod.event.KeySym.ESCAPE], "Save and return to the menu")

# Part-8. Exercise 2: Scroll the message panel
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
```

The names lose their `KEY_` prefix: inside a module called `keys`, `keys.KEY_PICKUP` says "key" twice, and `keys.PICKUP` reads better. It also makes the names regular. Before, some had the prefix (`KEY_PICKUP`), some had a suffix (`WAIT_KEYS`), and some had neither (`LOG_SCROLL_UP`).

`KEY_QUIT_GAME` did several jobs: quit from the menu and from the game-over screen, and save and leave during play. Now those are two commands, `QUIT` and `MAIN_MENU`, each with its own description. `KEY_EXIT` becomes `EXIT`.

!!! note "If you skipped Part 8 Exercise 2"
    You have no message log scrolling. Omit the two `LOG_SCROLL_*` commands here, and their lines in the rest of this part, including the `"Message log"` group of `HELP_SECTIONS`. Your help screen then shows three groups instead of four.

---

## Use the commands

The game now has to ask the commands instead of comparing keys. Most changes in `game/game_states.py` follow the same pattern: `key == keys.KEY_X` becomes `key in keys.X`.

`key_label` is no longer needed in this file, because each command builds its own label. Remove its import:

```diff
 from game.data import colors, config, keys
 from game.data.colors import Color
-from game.data.keys import key_label
 from game.message_log import MessageLog
```

### The main menu

The menu options no longer need a description of their own: the command has it. In `MainMenuState.on_render`:

```diff
         menu_options = [
-            (keys.KEY_NEW_GAME,  "Play a new game",    True),
-            (keys.KEY_CONTINUE,  "Continue last game", config.SAVE_PATH.exists()),
-            (keys.KEY_QUIT_GAME, "Quit",               True),
+            (keys.NEW_GAME, True),
+            (keys.CONTINUE, config.SAVE_PATH.exists()),
+            (keys.QUIT,     True),
         ]
```

And the loop that draws them, further down in the same method, reads the label and the description from each command:

```diff
-        key_labels = [key_label(sym) for sym, _, _ in menu_options]
-        key_width  = max(len(label) for label in key_labels) + 2
-        row_x      = x + 4
+        key_width = max(len(command.label) for command, _ in menu_options) + 2
+        row_x     = x + 4
 
-        for i, (label, (_, desc, enabled)) in enumerate(zip(key_labels, menu_options)):
+        for i, (command, enabled) in enumerate(menu_options):
             row = y + 3 + i
             fg = colors.MENU_TEXT if enabled else colors.MENU_TEXT_DISABLED
             # Draw the key bound to this option
             console.print(
                 row_x + 2,
                 row,
-                label,
+                command.label,
                 fg = colors.BLACK if enabled else colors.MENU_TEXT_DISABLED,
                 bg = colors.MENU_ACCENT if enabled else colors.MENU_BG,
             )
 
             # Draw the option description
             console.print(
                 row_x + key_width + 2,
                 row,
-                desc,
+                command.description,
                 fg = fg,
             )
```

The `zip` from Part 13 is gone: each option is now a command and a flag, and the command already knows its label.

`MainMenuState.event_keydown` used `match event.sym:` with one `case` per key. A `case keys.X:` pattern compares with `==`, and a key is never equal to a `Command`, so the `match` becomes a chain of `if` statements:

```diff
     def event_keydown(self, event: tcod.event.KeyDown) -> Action | BaseGameState | None:
-        match event.sym:
-            case keys.KEY_NEW_GAME:
-                engine = new_game()
-                return MainGameState(engine)
-
-            case keys.KEY_QUIT_GAME:
-                raise SystemExit()
-
-            case keys.KEY_CONTINUE:
-                if not config.SAVE_PATH.exists():
-                    return PopupMessageState(self, "No saved game to load.")
-
-                try:
-                    return load_game(config.SAVE_PATH)
-
-                except FileNotFoundError:
-                    return PopupMessageState(self, "No saved game to load.")
-
-                except (RuntimeError, OSError) as ex:
-                    return PopupMessageState(self, f"Failed to load save:\n{ex}")
+        key = event.sym
+
+        if key in keys.NEW_GAME:
+            engine = new_game()
+            return MainGameState(engine)
+
+        if key in keys.QUIT:
+            raise SystemExit()
+
+        if key in keys.CONTINUE:
+            if not config.SAVE_PATH.exists():
+                return PopupMessageState(self, "No saved game to load.")
+
+            try:
+                return load_game(config.SAVE_PATH)
+
+            except FileNotFoundError:
+                return PopupMessageState(self, "No saved game to load.")
+
+            except (RuntimeError, OSError) as ex:
+                return PopupMessageState(self, f"Failed to load save:\n{ex}")
 
         return None
```

The body of each branch is the same as before; only the test changed.

### During play

In `MainGameState.event_keydown`, movement asks `move_direction()`, and the other keys ask their command:

```diff
     def event_keydown(self, event: tcod.event.KeyDown) -> Action | BaseGameState | None:
         key = event.sym
 
         # Part-8. Exercise 2: Scroll the message panel
-        if key == keys.LOG_SCROLL_UP:
+        if key in keys.LOG_SCROLL_UP:
             MessageLog.scroll_up()
             return None
 
-        if key == keys.LOG_SCROLL_DOWN:
+        if key in keys.LOG_SCROLL_DOWN:
             MessageLog.scroll_down()
             return None
 
-        if key in keys.MOVE_KEYS:
-            dx, dy = keys.MOVE_KEYS[key]
+        direction = keys.move_direction(key)
+        if direction is not None:
+            dx, dy = direction
             return BumpAction(dx, dy)
 
-        if key in keys.WAIT_KEYS:
+        if key in keys.WAIT:
             return WaitAction()
 
-        if key == keys.KEY_QUIT_GAME:
+        if key in keys.MAIN_MENU:
             try:
                 self.engine.save_as(config.SAVE_PATH, self)
@@
-        if key == keys.KEY_PICKUP:
+        if key in keys.PICKUP:
             return PickupAction()
 
-        if key == keys.KEY_INVENTORY:
+        if key in keys.INVENTORY:
             return InventoryUseState(self.engine)
 
-        if key == keys.KEY_DROP:
+        if key in keys.DROP:
             return InventoryDropState(self.engine)
```

If you did Part 10 Exercise 3, the loop over the item keys at the end of this method does not change: item keys are still plain keys.

`GameOverState.event_keydown`:

```diff
-        if event.sym == keys.KEY_QUIT_GAME:
+        if event.sym in keys.QUIT:
```

`GameOverState.on_render`, so the hint names the key that really quits:

```diff
-        hint    = "Press ESC to quit"
+        hint    = f"Press {keys.QUIT.label} to quit"
```

!!! note "If you completed Part 13 Exercise 1"
    Your `GameOverState.on_render` builds its hint with `key_label(keys.KEY_QUIT_GAME)` instead of the line above. Use the command's label, `hint_key = keys.QUIT.label`, now that `key_label` is no longer imported here.

### Inventory and targeting

`InventoryState.event_keydown` checks `EXIT` first, right after `key = event.sym`, and drops the old check further down:

```diff
         key = event.sym
+        if key in keys.EXIT:
+            return MainGameState(self.engine)
```

```diff
-        if key == keys.KEY_EXIT:
-            return MainGameState(self.engine)
-
```

The order matters once Part 28 lets the player change the keys. If `EXIT` gets a letter or a number and the item keys were checked first, they would see that key first and use an item instead of closing the overlay. With `EXIT` checked first, the key always closes it.

`SelectIndexState.event_keydown` moves the cursor with the same movement commands as the player, so a player who changes the movement keys also changes the cursor keys:

```diff
     def event_keydown(self, event: tcod.event.KeyDown) -> Action | BaseGameState | None:
         key = event.sym
-        if key in keys.MOVE_KEYS:
+        direction = keys.move_direction(key)
+        if direction is not None:
             modifier = 1
             if event.mod & keys.CURSOR_FAST:
                 modifier *= 5
             if event.mod & keys.CURSOR_FASTER:
                 modifier *= 10
 
             x, y = self.engine.mouse_location
-            dx, dy = keys.MOVE_KEYS[key]
+            dx, dy = direction
             x = max(0, min(x + dx * modifier, self.engine.game_map.width - 1))
             y = max(0, min(y + dy * modifier, self.engine.game_map.height - 1))
             self.engine.mouse_location = x, y
 
             return None
 
-        if key in keys.KEY_SELECT:
+        if key in keys.SELECT:
             x, y = self.engine.mouse_location
             if self.engine.game_map.in_bounds(x, y):
                 return self.on_index_selected(x, y)
 
             return None
 
-        if key == keys.KEY_EXIT:
+        if key in keys.EXIT:
             return MainGameState(self.engine)
```

The modifier checks do not change: modifiers are still plain flags.

!!! tip "Run it now"
    If you run `uv run main.py` now, the game should look and play exactly as at the end of Part 14. That is the point of this step: we changed how keys are stored, not what they do. Walk in all eight directions, wait with `.`, pick up an item, open the inventory and close it with `Esc`, read a scroll that needs a target and move the cursor, and leave with `Esc`. The menu should show the same three options.

    A refactor that changes nothing visible is the hardest kind to check by eye, so it is a good habit to try every key once now. If one does nothing, search `game_states.py` for a `keys.KEY_` that is still there.

---

## The help screen

The help screen is a popup over the game, so it can reuse `PopupMessageState` from Part 14. It needs two small changes.

### A title for the popup

The popup always says " Message " on its frame. Add a `title` parameter, with that word as the default so the menu popups keep working unchanged:

```diff
 class PopupMessageState(BaseGameState):
     """Display a message rendered over the parent state with a darkened overlay."""
 
-    def __init__(self, parent_state: BaseGameState, text: str) -> None:
+    def __init__(self, parent_state: BaseGameState, text: str, title: str = "Message") -> None:
         self.parent = parent_state
         self.text   = text
+        self.title  = title
 
     def on_render(self, console: tcod.console.Console) -> None:
@@
-        title = " Message "
+        title = f" {self.title} "
```

### Text in columns

The popup centers each line on its own. That is right for a short message, but the help screen is a table: keys on the left, descriptions in a column on the right. If each line is centered separately, short lines move right and long lines move left, and the columns break.

The fix is to center the text as one block: find the longest line, and start every line at the same `x`. Replace the drawing loop near the end of `on_render`:

```diff
-        for i, line in enumerate(lines):
-            # Draw each message line centered inside the popup
-            console.print(
-                console.width // 2,
-                y + 2 + i,
-                line,
-                fg        = colors.POPUP_TEXT,
-                bg        = colors.POPUP_BG,
-                alignment = tcod.constants.CENTER,
-            )
+        # Center the text as one block, so lines that start in the same column stay aligned
+        text_x = (console.width - max(len(line) for line in lines)) // 2
+        for i, line in enumerate(lines):
+            # Draw each message line inside the popup
+            console.print(
+                x    = text_x,
+                y    = y + 2 + i,
+                text = line,
+                fg   = colors.POPUP_TEXT,
+                bg   = colors.POPUP_BG,
+            )
```

A one-line message looks the same as before. A message with several lines, such as `"Failed to load save:"` followed by the error, is now aligned on the left inside the popup instead of each line centered.

### What the help screen shows

Back in `game/data/keys.py`, add a command for the help screen next to the other in-game commands:

```diff
 DROP      = Command([tcod.event.KeySym.D],      "Drop an item")
+HELP      = Command([tcod.event.KeySym.F1],     "Show this help")
 MAIN_MENU = Command([tcod.event.KeySym.ESCAPE], "Save and return to the menu")
```

`F1` is the help key in many programs, and it has one more advantage: it is in the same place on every keyboard. A key like `?` is not. On an English keyboard it is `Shift` plus `/`, on a Spanish keyboard it is `Shift` plus another key, and SDL reports the key, not the character, so the game would see a different key on each layout.

Then, after the modifiers, list what the help screen shows, in groups:

```python
HELP_SECTIONS = {
    "Movement": [
        MOVE_UP, MOVE_DOWN, MOVE_LEFT, MOVE_RIGHT,
        MOVE_UP_LEFT, MOVE_UP_RIGHT, MOVE_DOWN_LEFT, MOVE_DOWN_RIGHT,
        WAIT,
    ],
    "Actions":     [PICKUP, INVENTORY, DROP, HELP, MAIN_MENU],
    "Message log": [LOG_SCROLL_UP, LOG_SCROLL_DOWN],
}

TARGETING_HELP = [SELECT, EXIT]

TARGETING_MODIFIERS = [
    ("[ Shift ] + move", "Move the cursor 5 tiles"),
    ("[ Ctrl ] + move",  "Move the cursor 10 tiles"),
]
```

`HELP_SECTIONS` maps a group title to its commands. A dictionary keeps the order in which its keys were added, so the groups appear on screen in this order.

`TARGETING_HELP` is the targeting cursor's group. Its two modifier lines are not commands, so they go in `TARGETING_MODIFIERS` as fixed `(label, description)` pairs. Keep `SELECT` and `EXIT` as commands, not as their labels: a label written into a list is computed once, when Python imports the file, and would not change when Part 28 lets the player change the key.

This list is the one thing we still maintain by hand: a new in-game command must be added to one of the groups. But it is one line, in the same file, a few lines below the command itself.

### Build the text

Add this function to `game/game_states.py`, just above `PopupMessageState`:

```python
def _help_text() -> str:
    rows: list[tuple[str, str]] = []
    for section, commands in keys.HELP_SECTIONS.items():
        rows.append((section, ""))
        rows.extend((command.label, command.description) for command in commands)
        rows.append(("", ""))

    rows.append(("Targeting", ""))
    rows.extend((command.label, command.description) for command in keys.TARGETING_HELP)
    rows.extend(keys.TARGETING_MODIFIERS)

    label_width = max(len(label) for label, _ in rows)
    return "\n".join(f"{label:<{label_width}}  {description}" for label, description in rows)
```

First it collects rows of `(label, description)`: a title row for each group, one row per command, and an empty row between groups. Then it pads every label to the width of the longest one with `:<{label_width}` (left-aligned in a field of that width), so the descriptions start in the same column.

The labels are read from the commands every time the help opens. When Part 28 lets the player change a key, the help screen will show the new one with no change here.

### Open it with F1

In `MainGameState.event_keydown`, add the help command after the wait key:

```diff
         if key in keys.WAIT:
             return WaitAction()
 
+        if key in keys.HELP:
+            return PopupMessageState(self, _help_text(), title="Help")
+
         if key in keys.MAIN_MENU:
```

The popup draws the game behind it, darkened, and any key returns to the game. Opening the help does not use a turn: `event_keydown` returns a state, not an action, so no enemy moves.

### Show the help key on screen

A help screen helps only if the player knows it exists. Many games show a small hint in a corner, and the bottom right of our panel is a good place: it stays empty for the rest of the tutorial (the bars use the left side, and the message log never reaches the last columns), so the hint never covers anything. A dim color keeps it visible without drawing attention away from the map.

Add a color for it in `game/data/colors.py`, with the other UI colors:

```python
HELP_HINT           = Color(112, 112, 160)
```

In `game/hud.py`, import `keys`:

```diff
-from game.data import colors, config
+from game.data import colors, config, keys
```

and add this function at the end of the file:

```python
def render_help_hint(console: Console) -> None:
    hint = f"{keys.HELP.label} Help"
    console.print(
        x    = console.width - len(hint),
        y    = console.height - 1,
        text = hint,
        fg   = colors.HELP_HINT,
    )
```

The text comes from `keys.HELP.label`, not from a fixed `"[ F1 ]"`. If the help ever gets another key, the hint shows that key.

Finally, draw the hint from `MainGameState`, the only screen where `F1` works. `Engine.render()` would be the wrong place: it also draws the map under the inventory and the targeting cursor, where `F1` does nothing. Import `hud` at the top of `game/game_states.py`:

```diff
+from game import hud
 from game.actions import (
```

Then add this method at the end of `MainGameState`:

```python
    def on_render(self, console: tcod.console.Console) -> None:
        super().on_render(console)
        hud.render_help_hint(console)
```

![Help screen](images/window_help.png)

!!! tip "Run it now"
    If you run `uv run main.py` now, `[ F1 ] Help` should appear in the bottom right corner during play. Press `F1`: the help screen should open over the dimmed map, with four groups: Movement, Actions, Message log, and Targeting (three without Message log, if you skipped Part 8 Exercise 2). The descriptions should form a straight column. Press any key to close it, and check that no enemy moved while it was open.

    Open and close it a few times, also right after a fight. It is a good habit to check that a screen which should not cost a turn really does not.

---

## Complete file listing for Part 15

Most of the work in this part is in `game/data/keys.py`. Open the box below to compare your file with the complete version (the item keys at the end come from Part 10 Exercise 4 and Parts 11 and 12; skip them if you did not do those exercises).

??? example "Complete game/data/keys.py"

    ```python
    from __future__ import annotations

    from dataclasses import dataclass

    import tcod.event

    _SPECIAL_KEY_NAMES = {
        tcod.event.KeySym.ESCAPE: "Esc",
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
    HELP      = Command([tcod.event.KeySym.F1],     "Show this help")
    MAIN_MENU = Command([tcod.event.KeySym.ESCAPE], "Save and return to the menu")

    # Part-8. Exercise 2: Scroll the message panel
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

    HELP_SECTIONS = {
        "Movement": [
            MOVE_UP, MOVE_DOWN, MOVE_LEFT, MOVE_RIGHT,
            MOVE_UP_LEFT, MOVE_UP_RIGHT, MOVE_DOWN_LEFT, MOVE_DOWN_RIGHT,
            WAIT,
        ],
        "Actions":     [PICKUP, INVENTORY, DROP, HELP, MAIN_MENU],
        "Message log": [LOG_SCROLL_UP, LOG_SCROLL_DOWN],
    }

    TARGETING_HELP = [SELECT, EXIT]

    TARGETING_MODIFIERS = [
        ("[ Shift ] + move", "Move the cursor 5 tiles"),
        ("[ Ctrl ] + move",  "Move the cursor 10 tiles"),
    ]

    # Part-10. Exercise 4: Item hotkey constants and key_label
    HEALTH_POTION    = tcod.event.KeySym.H
    BACKPACK_SCROLL  = tcod.event.KeySym.B
    CONFUSION_SCROLL = tcod.event.KeySym.C
    FIREBALL_SCROLL  = tcod.event.KeySym.F
    LIGHTNING_SCROLL = tcod.event.KeySym.L
    MAPPING_SCROLL   = tcod.event.KeySym.M  # Part-11. Exercise 1: Scroll of mapping
    DRAIN_SCROLL     = tcod.event.KeySym.R  # Part-11. Exercise 2: Drain scroll
    TELEPORT_SCROLL  = tcod.event.KeySym.T  # Part-11. Exercise 3: Teleport scroll
    ```

The other changes:

**`game/game_states.py`**: every key check uses a command; `_help_text()`; `PopupMessageState` gains a `title` and draws its text as one block; `F1` opens the help in `MainGameState`, which also draws the hint

**`game/hud.py`**, **`game/data/colors.py`**: the `[ F1 ] Help` hint in the bottom right corner

---

## Testing Part 15

Run the game with `uv run main.py` (or `python main.py`):

- [ ] The main menu shows the same three options as in Part 14, and `N`, `C`, and `Esc` work
- [ ] All eight directions move the player, and `.` waits a turn
- [ ] `G`, `I`, and `D` pick up, use, and drop items
- [ ] A targeting scroll moves the cursor with the movement keys, faster with `Shift` and `Ctrl`, and `Enter` confirms
- [ ] `F1` opens the help screen with four groups (three without Part 8 Exercise 2) and aligned columns, and any key closes it
- [ ] Opening the help does not give enemies a turn
- [ ] `Esc` during play still saves and returns to the menu

---

## Summary

Keys are now data. Each command knows its keys and what it does, and the rest of the game reads from it.

Key additions:

- **`Command`**: a dataclass with a list of keys and a description; `in` asks whether a key belongs to it, and `label` builds the text shown to the player
- **Eight movement commands**: `MOVES` and `move_direction()` replace `MOVE_KEYS`; the targeting cursor uses them too
- **Context**: `Esc` is three commands (`MAIN_MENU`, `QUIT`, `EXIT`), because a key's meaning depends on the screen; item keys and modifiers stay plain values
- **Help screen**: `F1` opens a `PopupMessageState` whose text is built from `HELP_SECTIONS`, so it always shows the current keys; a dim `[ F1 ] Help` hint in the bottom right corner tells the player it exists

**Local Class Diagram**:

![classes](images/classes/part15_local_classes.png)

**File structure**:

```text
main.py
res/
├── curses_12x12.png
└── menu_background.png
game/
├── __init__.py
├── actions.py
├── dice.py
├── engine.py
├── exceptions.py
├── hud.py                      ← modified
├── game_states.py              ← modified
├── message_log.py
├── setup_game.py
├── data/
│   ├── __init__.py
│   ├── colors.py               ← modified
│   ├── config.py
│   ├── keys.py                 ← modified
│   └── sprites.py
├── entities/
│   ├── __init__.py
│   ├── entity.py
│   ├── factories.py
│   ├── render_order.py
│   └── components/
│       ├── __init__.py
│       ├── ai.py
│       ├── base_component.py
│       ├── consumable.py
│       ├── fighter.py
│       └── inventory.py
└── map/
    ├── __init__.py
    ├── game_map.py
    ├── tile_types.py
    └── map_generator.py
```

---

## Exercises

The next parts assume you did these exercises. Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in, and when a later part builds on an exercise, it points out the code that comes from it.

1. **Friendlier key names**:

    The help screen shows `[ PAGEUP ]`, `[ RETURN ]`, and `[ UP ]`. These are SDL's names, not the ones printed on most keyboards. Make the labels read `[ PgUp ]`, `[ PgDn ]`, `[ Enter ]`, and `[ Up ]` (and the same for the other arrows), without changing any command.

    ??? note "Reference implementation"
        Every label goes through `key_label()`, and `_SPECIAL_KEY_NAMES` is checked first, so the change is only data. In `game/data/keys.py`:

        ```diff
         _SPECIAL_KEY_NAMES = {
             tcod.event.KeySym.ESCAPE: "Esc",
        +    # Part-15. Exercise 1: Friendlier key names
        +    tcod.event.KeySym.PAGEUP:   "PgUp",
        +    tcod.event.KeySym.PAGEDOWN: "PgDn",
        +    tcod.event.KeySym.RETURN:   "Enter",
        +    tcod.event.KeySym.UP:       "Up",
        +    tcod.event.KeySym.DOWN:     "Down",
        +    tcod.event.KeySym.LEFT:     "Left",
        +    tcod.event.KeySym.RIGHT:    "Right",
         }
        ```
