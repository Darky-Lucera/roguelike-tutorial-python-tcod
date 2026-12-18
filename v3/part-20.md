# Part 20: The Run Summary

A run ends, the panel says *GAME OVER* or *VICTORY*, and that is all. How deep did you get? How many orcs fell? What killed you? The game knew all of this a moment ago, and now it is gone. In this part we keep a record of the run, show it on the final screen, and write it to a text file that stays on disk.

---

## What You Will Build

By the end of this part, the final screen tells the story of the run: what killed you and on which floor, a card with the deepest floor, level, turns and gold, and a card with every kind of monster you killed, drawn with its own glyph and a bar that compares the counts. The victory screen shows the same cards in gold. Each run also leaves a *morgue file*, a plain text summary in `savegames/morgue/`, that you can open, keep and share.

![The game-over screen with the run summary](images/part_20_gameover.png)

## Learning goals

In this part we will:

- Keep the numbers of a run in one small object, `RunStats`, attached to the player
- Count turns and kills at the exact moment they happen
- Remember what killed the player
- Count by name with `collections.Counter`
- Draw the summary as two cards on the final screen
- Write a morgue file in plain text, for people to read

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [A record of the run](#a-record-of-the-run). You can come back here at any time, even after you finish the tutorial.

### Morgue files

Classic roguelikes write a report when a character dies. Angband calls it a *character dump*, NetHack a *dumplog*, and Dungeon Crawl Stone Soup (DCSS) a *morgue file*. The last name fits well: the file describes the body. It lists what the character carried, what they killed, how they died, and the last messages before the end.

Players use these files to learn from a death ("I had three healing potions and never drank them"), to compare runs, and to share them. The public DCSS servers publish the morgue file of every game played on them, so anyone can read how the best players won, and how everyone else died. Our file names copy the DCSS style: `morgue-`, then the date and time.

### Count at the right moment

A counter is only useful if it goes up at the right place in the code. Count kills in the melee attack, and the kills from a fireball are lost. Count every monster that dies, and you also count the troll that a confused orc killed for you, which is not your kill. Count turns where a key is pressed, and a pickup on an empty tile, which the game refuses and which costs no turn, adds one.

So for each number we ask the same question: *which line of code is the one moment when this thing really happens?* That line is where the counter goes, and nowhere else.

### A file for people, a file for the program

The game already writes one file: the save, since Part 14. It is a pickle, a format for the program. Only Python can read it, and only with the same classes that wrote it.

The morgue file is for people. It is plain text with aligned columns, so any editor can open it, and it will still make sense in ten years, when the code that wrote it has changed completely. The exercises add a third kind of file: JSON, which a program can read back and a person can still understand.

---

## A record of the run

!!! info "Where you stand"
    This part starts from the end of Part 19. Some listings show lines from earlier exercises (marked with comments like `# Part-13. Exercise 1`). If you skipped an exercise, skip its lines too; each one is pointed out where it appears.

We need a place for the numbers of a run. They belong to the player: they describe what *this* player did. So we create a small class for them and attach an instance to the player. Create a new file, `game/run_stats.py`:

```python
from __future__ import annotations

from collections import Counter
from dataclasses import dataclass, field
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from game.data.colors import Color
    from game.entities.entity import Actor


@dataclass
class RunStats:
    """What the player did during one run."""

    turns: int                               = 0
    kills: Counter[str]                      = field(default_factory=Counter)
    kill_looks: dict[str, tuple[str, Color]] = field(default_factory=dict)
    killed_by: str | None                    = None

    @property
    def total_kills(self) -> int:
        return self.kills.total()

    def record_kill(self, victim: Actor) -> None:
        self.kills[victim.name] += 1
        self.kill_looks[victim.name] = (victim.char, victim.color)
```

`@dataclass` writes `__init__()` for us, as in Part 15, so `RunStats()` creates a record with every counter at its default. The four fields:

- **`turns`**: the turns the player has played.
- **`kills`**: how many monsters of each kind the player killed, by name: `{"Orc": 9, "Troll": 6}`.
- **`kill_looks`**: the glyph and color of each kind, so the final screen can draw a small `o` in orc green next to the name.
- **`killed_by`**: what killed the player, or `None` while they are alive (and after a victory).

!!! tip "`field(default_factory=...)`"
    Part 19 warned about mutable defaults: a default list is created once and shared by every call. Dataclasses have the same trap, and they refuse to run with it: `kills: Counter[str] = Counter()` raises a `ValueError` when Python reads the class. `field(default_factory=Counter)` gives the dataclass a function to call instead, so each new `RunStats` gets its own empty `Counter`.

!!! tip "`collections.Counter`"
    A `Counter` is a dictionary made for counting. A missing key counts as `0`, so `kills["Orc"] += 1` works the first time without checking whether `"Orc"` is already there. It also has two methods we use in this part: `most_common()` returns the pairs sorted from the highest count to the lowest, and `total()` adds all the counts.

Now every actor gets the attribute. In `game/entities/entity.py`, import the type for the type checker:

```diff
     from game.entities.components.level import Level
     from game.map.game_map import GameMap
+    from game.run_stats import RunStats
```

and add it at the end of `Actor.__init__()`:

```diff
         self.drops = drops if drops is not None else []

+        self.run_stats: RunStats | None = None
+
     @property
     def is_alive(self) -> bool:
```

Every actor has the attribute, but only the player gets a real record. Monsters keep `None`. A record per monster would cost nothing to add, but it would say the wrong thing: that the game cares how many kills an orc has. `None` says clearly that only the player keeps score. (It would also work in a game with two players: each one would get a record.)

The player gets the record when a new game starts. In `game/setup_game.py`:

```diff
 from game.game_world import GameWorld
 from game.message_log import MessageLog
+from game.run_stats import RunStats
```

```diff
     player = copy.deepcopy(factories.player)
+    player.run_stats = RunStats()
```

Each new game copies the player template and gives the copy a fresh, empty record. The template itself never gets one, so nothing from an old run can leak into a new one.

Most of the game reaches the player through the engine, so the engine gets a shortcut. In `game/engine.py`:

```diff
 from game.message_log import MessageLog
+from game.run_stats import RunStats
```

```diff
         self.won = False

+    @property
+    def run_stats(self) -> RunStats:
+        run_stats = self.player.run_stats
+        assert run_stats is not None, "the player always keeps run stats"
+        return run_stats
+
     def update_fov(self) -> None:
```

The type of `player.run_stats` is `RunStats | None`, because the player is an `Actor` like any other. But the player always has a record, so the `assert` states that rule, and the type checker knows that the property returns a `RunStats`. Code that reads `engine.run_stats.turns` needs no `None` check.

The save file needs no change. Part 14 pickles the whole engine, the player is part of it, and the record is part of the player. Save in the middle of a run, load it, and the counters are where you left them.

---

## Counting turns

A turn passes when the player's action succeeds. That moment already has a place in `Engine.take_turn()` (`game/engine.py`): after `action.perform()` returns without an `Impossible`, and before the enemies move. Add the counter there:

```diff
         except Impossible as ex:
             MessageLog.add_message(str(ex), colors.INVALID)
             return False

-        # Part-1. Exercise 3: Add a wait action
-        self.turn_count += 1
+        self.run_stats.turns += 1

         if self.player.is_alive:
             self.handle_enemy_turns()
```

If you skipped Part 1 Exercise 3, there is no `turn_count` line to remove: just add the `run_stats.turns` line.

An action that fails with `Impossible`, such as a pickup where there is nothing to pick up, returns before this line, so it does not count. A bump into a wall is different: it raises nothing, so it still costs a turn, as it has since Part 6. A scroll that needs a target never reaches `take_turn()` when you choose it: it only opens the targeting screen. The turn is counted later, when the target is chosen and the `ItemAction` really happens.

!!! note "If you did Part 1 Exercise 3"
    Your engine already counts turns in `turn_count`, and the diff above replaces your line. Now remove the old counter from `Engine.__init__()` in `game/engine.py`:

    ```diff
    -        # Part-1. Exercise 3: Add a wait action
    -        self.turn_count    = 0
    -
             self.won = False
    ```

    and make the `Turns:` line at the bottom of the screen read the new one, in `Engine.render()`:

    ```diff
             # Part-1. Exercise 3: Add a wait action
    -        console.print(x=0, y=console.height - 1, text=f"Turns: {self.turn_count}")
    +        console.print(x=0, y=console.height - 1, text=f"Turns: {self.run_stats.turns}")
    ```

    The line stays on screen. It is still the easiest way to see that waiting costs a turn.

!!! tip "Run it now"
    If you did Part 1 Exercise 3 and run the game now, you can watch the new counter at work. Start a new game: saves from Part 19 stop working in this part, as the next section explains. Press the pickup key a few times on an empty tile, and the `Turns:` line does not change. Wait a few turns, and it goes up by one each time. Checking a change like this right away is a good habit: it is still small, and easy to fix.

    If you skipped the exercise, there is nothing new to see yet. The final screen shows the turns later in this part.

---

## Counting kills

A monster dies in exactly one place: `Fighter.take_damage()`, when its hit points reach zero. Melee, lightning, fireball, drain and the trapped chest all end there, and since Part 17 they all pass the `source` of the damage. So that is where we count kills, and where we learn what killed the player.

In `game/entities/components/fighter.py`:

```diff
         if self.hp == 0:
+            # die() changes the glyph and color that record_kill() saves, so record the kill first
+            if (
+                isinstance(source, Actor)
+                and source is not self.entity
+                and source.run_stats is not None
+            ):
+                source.run_stats.record_kill(self.entity)
+            if self.entity.run_stats is not None:
+                if source is self.entity:
+                    self.entity.run_stats.killed_by = "your own hand"
+                else:
+                    self.entity.run_stats.killed_by = f"the {source.name}"
             self.die(source)
```

The two `if` blocks answer two questions:

- **Does the source keep score?** Only the player has a record, so a kill counts only when the player made it. A chest is not an actor and has no record at all, so `isinstance(source, Actor)` is checked first. Each condition goes on its own line, inside parentheses, so the three checks read as a list. A confused orc that kills a troll gets nothing, and neither does the player: they did not kill it. A player who dies by their own hand does not count as their own kill either.
- **Does the victim keep score?** Again, only the player. When the player dies, we write down who or what did it: `"the Troll"`, `"the Chest"`, or `"your own hand"` if the player killed themselves.

The order matters. `die()` turns the actor into a corpse: its glyph becomes `%` and its color red. `record_kill()` saves the look of the monster, so it runs before that happens.

!!! info "Can the player kill themselves?"
    Yes. The fireball of Part 12 burns every actor in the blast, the player too. Throw one at a monster next to you with low HP, and the panel says *Killed by your own hand*.

!!! warning "Old save files break"
    This part adds an attribute: `run_stats` on actors. A save from Part 19 loads, but its player has no record, and the game crashes with an `AttributeError` the first time it reads the record: on the first turn, or as soon as the screen is drawn if you have the `Turns:` line from Part 1 Exercise 3.

    Delete `savegames/savegame.sav` before testing, as in Part 17.

---

## The summary

The final screen and the morgue file show the same summary, so we compute it once, in a new module. Create `game/morgue.py`; we add the file-writing part to it in a moment:

```python
from __future__ import annotations

from collections import Counter
from datetime import datetime
from pathlib import Path
from typing import TYPE_CHECKING

from game.data import config
from game.message_log import MessageLog

if TYPE_CHECKING:
    from game.engine import Engine


def describe_outcome(engine: Engine) -> str:
    floor = engine.game_world.current_floor
    if engine.won:
        return f"Won on floor {floor}"

    return f"Killed by {engine.run_stats.killed_by} on floor {floor}"


def summary_rows(engine: Engine) -> list[tuple[str, str]]:
    """The short summary shown on the final screen and at the top of the morgue file."""
    player = engine.player
    return [
        ("Deepest floor", str(len(engine.game_world.floors))),
        ("Level",         str(player.level.current_level)),
        ("Turns",         str(engine.run_stats.turns)),
        ("Gold",          str(player.inventory.gold)),
    ]
```

`describe_outcome()` turns the end of the run into one line: *Killed by the Troll on floor 4*, or *Won on floor 10*.

`summary_rows()` returns pairs of label and value, already as text, so that the screen and the file can lay them out each in their own way.

The deepest floor needs no counter of its own. `GameWorld.floors` (Part 16) gets a new map each time the player goes down a staircase for the first time, and never loses one. Its length *is* the deepest floor reached, even if the player died after going back up to heal.

---

## The final screen

The summary goes on the game-over panel as two **cards**: blocks with a title and a darker background. The left card, *Run*, holds the summary rows. The right card, *Kills*, has one row per kind of monster, with a bar behind the name that shows how the counts compare.

The cards need two colors on each screen: one for the card background, and a brighter one for the bars. In `game/data/colors.py`:

```diff
 GAME_OVER_ACCENT    = Color(160,  32,  32)  # Part-13. Exercise 1: Return to main menu on death
+GAME_OVER_ROW_BG    = Color( 64,  12,  16)
+GAME_OVER_KILL_BAR  = Color(112,  26,  34)

 # Victory screen colors
 VICTORY_FRAME       = Color(255, 210,  80)
 VICTORY_PANEL_BG    = Color( 36,  28,   4)
+VICTORY_ROW_BG      = Color( 64,  50,  10)
+VICTORY_KILL_BAR    = Color(112,  88,  18)
```

If you skipped Part 13 Exercise 1, you have no `GAME_OVER_ACCENT`; add the new lines after `GAME_OVER_DIM`.

In `game/game_states.py`, import the summary functions:

```diff
 from game.message_log import MessageLog
+from game.morgue import describe_outcome, summary_rows
 from game.setup_game import load_game, new_game
```

The colors and the card size go into `GameOverState` as class variables. This is the room that Part 19 left in the alignment. `VictoryState` changes the colors and keeps the rest:

```diff
 class GameOverState(GameState):
     TITLE        = "GAME OVER"
     MESSAGE      = "The dungeon claims another adventurer"
     FG_COLOR     = colors.GAME_OVER_FRAME
     BG_COLOR     = colors.GAME_OVER_PANEL_BG
+    ROW_BG_COLOR = colors.GAME_OVER_ROW_BG
+    BAR_COLOR    = colors.GAME_OVER_KILL_BAR
+    CARD_WIDTH   = 21
+    CARD_GAP     = 2
```

```diff
 class VictoryState(GameOverState):
     TITLE        = "VICTORY"
     MESSAGE      = "The Durum is yours. You beat the dungeon!"
     FG_COLOR     = colors.VICTORY_FRAME
     BG_COLOR     = colors.VICTORY_PANEL_BG
+    ROW_BG_COLOR = colors.VICTORY_ROW_BG
+    BAR_COLOR    = colors.VICTORY_KILL_BAR
```

### Drawing the cards

Each card starts the same way: a title, and a block of background under it. Add three methods to `GameOverState`, after `on_render()`. The first draws that common part:

```python
    def _render_card(
        self,
        console: tcod.console.Console,
        x: int,
        y: int,
        height: int,
        title: str,
    ) -> None:
        console.print(x=x + 1, y=y, text=title, fg=colors.GAME_OVER_TITLE)
        console.draw_rect(
            x      = x,
            y      = y + 1,
            width  = self.CARD_WIDTH,
            height = height,
            ch     = ord(" "),
            bg     = self.ROW_BG_COLOR,
        )
```

The *Run* card writes each label on the left in a dim color and each value on the right in a bright one, so the eye goes to the numbers:

```python
    def _render_stats_card(
        self,
        console: tcod.console.Console,
        x: int,
        y: int,
        height: int,
        rows: list[tuple[str, str]],
    ) -> None:
        self._render_card(console, x, y, height, "Run")

        right = x + self.CARD_WIDTH - 2
        for i, (label, value) in enumerate(rows, start=1):
            console.print(x=x + 1, y=y + i, text=label, fg=colors.GAME_OVER_DIM)
            console.print(
                x         = right,
                y         = y + i,
                text      = value,
                fg        = colors.GAME_OVER_TEXT,
                alignment = tcod.constants.RIGHT,
            )
```

With `alignment=tcod.constants.RIGHT`, `x` is where the text *ends*, not where it starts. All the values end in the same column, whatever their length.

The *Kills* card is the more interesting one. Its title row shows the total on the right. Each row below it shows one kind of monster, most killed first:

```python
    def _render_kills_card(
        self,
        console: tcod.console.Console,
        x: int,
        y: int,
        height: int,
        kills: list[tuple[str, int]],
    ) -> None:
        self._render_card(console, x, y, height, "Kills")

        right = x + self.CARD_WIDTH - 2
        console.print(
            x         = right,
            y         = y,
            text      = str(self.engine.run_stats.total_kills),
            fg        = colors.GAME_OVER_DIM,
            alignment = tcod.constants.RIGHT,
        )

        if not kills:
            console.print(x=x + 1, y=y + 1, text="Nobody", fg=colors.GAME_OVER_DIM)
            return
```

The rows come next, in the same method:

```python
        most_kills = kills[0][1]
        bar_x      = x + 2
        for i, (name, count) in enumerate(kills, start=1):
            # The bar behind each name compares its count with the most killed monster
            bar_width = max(1, round((x + self.CARD_WIDTH - bar_x) * count / most_kills))
            console.draw_rect(
                x      = bar_x,
                y      = y + i,
                width  = bar_width,
                height = 1,
                ch     = ord(" "),
                bg     = self.BAR_COLOR,
            )

            # A black tile shows the glyph in its true color, as on the map
            char, color = self.engine.run_stats.kill_looks[name]
            console.print(x=x + 1, y=y + i, text=char, fg=color, bg=colors.BLACK)
            console.print(x=x + 3, y=y + i, text=name, fg=colors.GAME_OVER_TEXT)
            console.print(
                x         = right,
                y         = y + i,
                text      = str(count),
                fg        = colors.GAME_OVER_TEXT,
                alignment = tcod.constants.RIGHT,
            )
```

Each row has three layers, drawn from back to front:

1. **The bar**: a block of `BAR_COLOR` that starts behind the name. The most killed monster gets the full width; a monster killed half as often gets half. `max(1, ...)` keeps a bar of at least one tile for the rarest kill.
2. **The glyph**: the monster's own character and color from `kill_looks`, on a black tile. On the map, monsters stand on dark floor; on a red bar, a dark green troll would be hard to see.
3. **The text**: the name, and the count on the right. `console.print()` without `bg` keeps the background that is already there, so the text sits on top of the bar.

!!! tip "`enumerate(..., start=1)`"
    `enumerate()` counts from `0` by default. With `start=1`, the first row gets `1`, which is exactly the offset we need: row 0 is the card title.

### The panel

Now `on_render()` makes room for the new lines and calls the card methods. The panel gets taller and wider. In `GameOverState.on_render()`:

```diff
         title   = f" {self.TITLE} "
         message = self.MESSAGE
+        outcome = describe_outcome(self.engine)
         # Part-13. Exercise 1: Return to main menu on death
         hint_key  = keys.QUIT.label
         hint_text = "Return to menu"
         hint      = f"{hint_key} {hint_text}"
-        width   = max(len(title) + 4, len(message) + 6, len(hint) + 6)
-        height  = 6
+
+        stat_rows   = summary_rows(self.engine)
+        kills       = self.engine.run_stats.kills.most_common()
+        card_height = max(len(stat_rows), len(kills), 1)
+        cards_width = 2 * self.CARD_WIDTH + self.CARD_GAP
+
+        width   = max(
+            len(title) + 4,
+            len(message) + 6,
+            len(outcome) + 6,
+            len(hint) + 6,
+            cards_width + 6,
+        )
+        height  = card_height + 9
         x = (console.width  - width)  // 2
         y = (console.height - height) // 2
```

Both cards get the same height, so they line up: enough rows for the longer of the two lists, and at least one, for the *Nobody* row. The `+ 9` makes room for everything else: the frame, the message, the outcome, the card titles, the hint, and the empty lines between them.

If you skipped Part 13 Exercise 1, you build `hint` in a single line. Keep it as it is, and add everything else as shown.

Then draw the outcome under the message, and the two cards under it:

```diff
         # Draw the main game-over line
         console.print(
             x         = console.width // 2,
             y         = y + 2,
             text      = message,
             fg        = colors.GAME_OVER_TEXT,
             alignment = tcod.constants.CENTER,
         )

+        console.print(
+            x         = console.width // 2,
+            y         = y + 3,
+            text      = outcome,
+            fg        = colors.GAME_OVER_DIM,
+            alignment = tcod.constants.CENTER,
+        )
+
+        cards_x = x + (width - cards_width) // 2
+        self._render_stats_card(console, cards_x, y + 5, card_height, stat_rows)
+        self._render_kills_card(
+            console,
+            cards_x + self.CARD_WIDTH + self.CARD_GAP,
+            y + 5,
+            card_height,
+            kills,
+        )
+
         # Part-13. Exercise 1: Return to main menu on death
```

The hint keeps its place at `y + height - 2`, so it moves down with the taller panel on its own.

!!! tip "Run it now"
    If you run the game now, you can see both panels. The shortcut from Part 19 makes it quick: give Grakh `hp=1.0`, set `FINAL_FLOOR = 2`, and play. Kill a few monsters on floor 1, go down, and kill Grakh. Pick up the Durum: the victory panel shows your cards in gold. Start a new game and let a monster kill you: the red panel names it.

    Then die once without killing anything. The *Kills* card says *Nobody*, and the panel still lines up.

![The victory screen with the run summary](images/part_20_victory.png)

---

## The morgue file

The panel disappears when the player presses a key. The morgue file stays. It holds everything the panel shows, and more: the date, the seed, the final stats, the inventory, and the last messages of the log.

Add its settings to `game/data/config.py`. The folder goes next to the save file:

```diff
 # Paths
-_ROOT     = Path(__file__).parent.parent.parent
-RES_DIR   = _ROOT / "res"
-SAVE_DIR  = _ROOT / "savegames"
-SAVE_PATH = SAVE_DIR / "savegame.sav"
+_ROOT      = Path(__file__).parent.parent.parent
+RES_DIR    = _ROOT / "res"
+SAVE_DIR   = _ROOT / "savegames"
+SAVE_PATH  = SAVE_DIR / "savegame.sav"
+MORGUE_DIR = SAVE_DIR / "morgue"
```

and the number of log messages to keep, after the final floor settings:

```diff
 BOSS_ROOM_HEIGHT  = 14

+# Morgue file
+MORGUE_LAST_MESSAGES = 10
+
 # Limits by floor: (floor_minimum, value), sorted by floor
```

### Building the text

A morgue file is a list of sections, each with a title, a line under it, and some lines of content. Add a small helper to `game/morgue.py`, after `summary_rows()`:

```python
def _section(title: str, lines: list[str]) -> list[str]:
    return ["", title, "-" * len(title), *lines]
```

The empty string at the start leaves a blank line before each section. `*lines` unpacks the content into the new list.

Now the function that builds the whole text. It takes the date as a parameter instead of reading the clock itself, so the date in the file and the date in the file name are the same moment:

```python
def morgue_text(engine: Engine, date: datetime) -> str:
    fighter = engine.player.fighter
    stats   = engine.run_stats

    header = [
        f"{config.TITLE}: morgue file",
        "",
        f"Date:    {date:%Y-%m-%d %H:%M:%S}",
        f"Seed:    {engine.game_world.seed}",
        f"Result:  {describe_outcome(engine)}",
    ]

    rows       = summary_rows(engine)
    label_size = max(len(label) for label, _ in rows) + 1
    summary    = [f"{label + ':':<{label_size}}  {value}" for label, value in rows]

    final_stats = [
        f"HP:       {fighter.hp:.1f} / {fighter.max_hp:.1f}",
        f"Attack:   {fighter.attack:.1f}",
        f"Defense:  {fighter.defense:.1f}",
    ]
```

The seed is there for a reason: with `GAME_SEED` (Part 4), anyone can play the same dungeon again, and try to survive where you died.

Two format specs in this code are new:

- `{date:%Y-%m-%d %H:%M:%S}` formats a `datetime` with the same codes as `strftime()`: year, month, day, hour, minute and second.
- `{label + ':':<{label_size}}` pads the label to `label_size` characters, aligned left (`<`). The width itself comes from a variable, in a second pair of braces. Every value then starts in the same column.

The rest of the function, in the same body:

```python
    kills = [f"{count:4}  {name}" for name, count in stats.kills.most_common()]
    if kills:
        kills.append(f"{stats.total_kills:4}  Total")

    items     = Counter(item.name for item in engine.player.inventory.items)
    inventory = [f"{count:4}  {name}" for name, count in items.items()]

    last_messages = MessageLog.messages[-config.MORGUE_LAST_MESSAGES:]
    messages      = [message.full_text for message in last_messages]

    lines = [
        *header,
        *_section("Summary", summary),
        *_section("Final stats", final_stats),
        *_section("Kills", kills or ["None"]),
        *_section("Inventory", inventory or ["Empty"]),
        *_section("Last messages", messages),
    ]
    return "\n".join(lines) + "\n"
```

A second `Counter` groups the inventory: three health potions become one line, `3  Health Potion`. The last messages use `full_text`, which includes the `(x3)` of repeated messages, as in the log panel. `kills or ["None"]` uses the list if it has lines, and `["None"]` if it is empty.

### Writing the file

The last function writes the text to a new file, named after the date and time:

```python
def write_morgue(engine: Engine) -> Path:
    date = datetime.now()
    path = config.MORGUE_DIR / f"morgue-{date:%Y%m%d-%H%M%S}.txt"
    path.parent.mkdir(parents=True, exist_ok=True)
    # "x" fails if the file already exists, so a run never replaces an older report
    with path.open("x", encoding="utf-8") as file:
        file.write(morgue_text(engine, date))
    return path
```

`mkdir(parents=True, exist_ok=True)` creates the folder the first time and does nothing after that. `encoding="utf-8"` makes the file the same on every system; without it, Python versions before 3.15 use an older encoding on Windows.

Mode `"x"` opens a new file for writing, but fails with `FileExistsError` if the file is already there. Two runs get the same name only if they end in the same second, which does not happen in normal play, but a report should never replace another one. `FileExistsError` is a kind of `OSError`, so the next step handles it like any other failed write.

The file is written when the run ends. `GameOverState.on_enter()` already runs at that moment to delete the save (Part 14), and `VictoryState` inherits it. In `game/game_states.py`, import the new function:

```diff
-from game.morgue import describe_outcome, summary_rows
+from game.morgue import describe_outcome, summary_rows, write_morgue
```

and add the morgue to `on_enter()`:

```diff
     def on_enter(self) -> None:
         try:
             config.SAVE_PATH.unlink(missing_ok=True)
         except OSError:
             logger.exception("Could not delete the save file.")

+        # A failed write loses the morgue file, never the final screen
+        try:
+            path = write_morgue(self.engine)
+        except OSError:
+            logger.exception("Failed to write the morgue file.")
+        else:
+            MessageLog.add_message(f"Morgue file saved as {path.name}.")
+
```

Writing a file can fail: the disk is full, or the folder is read-only. The morgue file is a nice extra, not a reason to crash at the end of a run, so we catch `OSError`, log it with the `logger` from Part 14, and continue. The final screen appears either way.

!!! tip "`try`, `except`, `else`"
    The `else` block runs only if the `try` block raised nothing. We could put the message inside the `try`, after `write_morgue()`, but then an error in the message itself would also be caught and reported as a failed write. `else` keeps the `try` block to the one line that can really fail.

!!! tip "Run it now"
    If you play a short run now and die, the log says *Morgue file saved as morgue-...txt.* Open the file in `savegames/morgue/` with any text editor. It looks like this:

    ```text
    Roguelike Tutorial: morgue file

    Date:    2026-12-12 17:26:45
    Seed:    53
    Result:  Killed by the Troll on floor 4

    Summary
    -------
    Deepest floor:  4
    Level:          3
    Turns:          1277
    Gold:           60

    Final stats
    -----------
    HP:       0.0 / 50.0
    Attack:   7.0
    Defense:  2.0

    Kills
    -----
      37  Troll
       2  Orc
      39  Total

    Inventory
    ---------
       1  Confusion Scroll

    Last messages
    -------------
    You picked up the Confusion Scroll!
    The eyes of the Orc look vacant, as it starts to stumble around!
    Troll attacks Player for 1.8 hit points.
    Player attacks Troll for 7.0 hit points.
    Troll attacks Player for 1.8 hit points.
    Player attacks Troll for 7.0 hit points.
    The Troll is dead!
    The Orc is no longer confused.
    Troll attacks Player for 1.8 hit points.
    You died!
    ```

    The log panel shows one more line than the file: *Morgue file saved as ...* is added after the file is written, so it cannot be in it.

    Play two more runs. Each one leaves its own file, and none replaces another. Two lines of the file make it worth sharing: the seed, so a friend can play the same dungeon, and the inventory, so they can tell you which potion you forgot to drink.

When it all works, set `FINAL_FLOOR = 10` again and give Grakh back his `hp=110.0`.

---

## Testing your work

Run the game with `uv run main.py` (or `python main.py`). `FINAL_FLOOR = 2` and Grakh at `hp=1.0` save time for the victory checks:

- [ ] Dying shows *Killed by the ... on floor N* under the message, with the monster that dealt the last hit
- [ ] The *Run* card shows the deepest floor, even after going back up a floor before dying
- [ ] The *Kills* card lists each kind of monster with its glyph and color, most killed first, and the total in its title row
- [ ] A run with no kills shows *Nobody*, and the panel keeps its shape
- [ ] A pickup on an empty tile does not count as a turn; waiting and bumping into a wall do
- [ ] Saving, quitting and continuing keeps the turns and the kills
- [ ] Winning shows *Won on floor 10* (or 2, with the shortcut) and the cards in gold
- [ ] Each run writes a new file in `savegames/morgue/`, and its numbers match the panel

---

## Summary

The game now remembers what happened in a run. Key additions:

- **`RunStats`**: a dataclass on the player (`Actor.run_stats`, `None` for monsters) with turns, kills by name, the look of each kind of monster, and what killed the player
- **Counting at the right moment**: turns after an action succeeds in `Engine.take_turn()`, kills and the cause of death in `take_damage()`, before `die()` changes the look of the corpse
- **`Engine.run_stats`**: a property that returns the player's record, with an `assert` for the type checker
- **`collections.Counter`** for counting by name, with `most_common()` and `total()`
- **`game/morgue.py`**: `describe_outcome()` and `summary_rows()` shared by the screen and the file; `morgue_text()` and `write_morgue()` for the plain text report
- **Two cards on the final screen**, with right-aligned values and proportional bars behind the monster names
- **`on_enter()`** writes the morgue file, and a failed write never blocks the final screen

**Local Class Diagram**:

![classes](images/classes/part20_local_classes.png)

**File structure**:

```text
main.py
game/
├── __init__.py
├── actions.py
├── dice.py
├── engine.py                   ← modified
├── exceptions.py
├── game_world.py
├── hud.py
├── game_states.py              ← modified
├── message_log.py
├── morgue.py                   ← new
├── run_stats.py                ← new
├── setup_game.py               ← modified
├── data/
│   ├── __init__.py
│   ├── colors.py               ← modified
│   ├── config.py               ← modified
│   ├── keys.py
│   └── sprites.py
├── entities/
│   ├── __init__.py
│   ├── entity.py               ← modified
│   ├── factories.py
│   ├── render_order.py
│   └── components/
│       ├── __init__.py
│       ├── ai.py
│       ├── base_component.py
│       ├── consumable.py
│       ├── fighter.py          ← modified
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

The four exercises build on each other. The first one keeps a record of every run; the next three use that record.

1. **Graveyard**:

    The morgue files are for people. Now keep a record for the program: at the end of each run, add a short summary of it to `savegames/graveyard.json`, a list with one entry per run. Keep every run, not only the last few: the next exercises compare a new run with all the old ones.

    Why JSON and not pickle? Think about what happens to the file when you change a class next month.

    ??? note "Reference implementation"
        A pickle stores Python objects, so it breaks when their classes change (you saw it in Part 14, Exercise 1). JSON stores only plain data: numbers, strings, booleans, lists and dictionaries. Any program can read it, and a person can open it in an editor.

        Add the path to `game/data/config.py`:

        ```diff
         MORGUE_DIR = SAVE_DIR / "morgue"
        +GRAVEYARD_PATH = SAVE_DIR / "graveyard.json"  # Part-20. Exercise 1: Graveyard
        ```

        Create `game/graveyard.py`:

        ```python
        # Part-20. Exercise 1: Graveyard
        from __future__ import annotations

        import json
        import logging
        from datetime import datetime
        from typing import TYPE_CHECKING, TypedDict, TypeGuard, get_type_hints

        from game.data import config
        from game.morgue import describe_outcome

        if TYPE_CHECKING:
            from game.engine import Engine

        logger = logging.getLogger(__name__)


        class RunRecord(TypedDict):
            date: str
            outcome: str
            won: bool
            deepest_floor: int
            level: int
            turns: int
            kills: int
            gold: int


        def make_record(engine: Engine) -> RunRecord:
            player = engine.player
            return {
                "date":          f"{datetime.now():%Y-%m-%d}",
                "outcome":       describe_outcome(engine),
                "won":           engine.won,
                "deepest_floor": len(engine.game_world.floors),
                "level":         player.level.current_level,
                "turns":         engine.run_stats.turns,
                "kills":         engine.run_stats.total_kills,
                "gold":          player.inventory.gold,
            }
        ```

        A `TypedDict` is a plain dictionary at run time, so `json` can write it as it is. For the type checker it lists the keys and the type of each value, so `run["kills"]` is an `int` and a typo like `run["kils"]` is an error.

        Reading and writing, in the same file:

        ```python
        def _is_record(value: object) -> TypeGuard[RunRecord]:
            if not isinstance(value, dict):
                return False

            fields = get_type_hints(RunRecord)
            return all(isinstance(value.get(name), kind) for name, kind in fields.items())


        def load_runs() -> list[RunRecord]:
            try:
                text = config.GRAVEYARD_PATH.read_text(encoding="utf-8-sig", errors="replace")
            except FileNotFoundError:
                return []
            except OSError:
                logger.exception("Failed to read the graveyard.")
                return []

            # A broken file loses the old runs, but the game must still start
            try:
                data: object = json.loads(text)
            except json.JSONDecodeError:
                logger.exception("The graveyard file is broken; starting a new one.")
                return []

            if not isinstance(data, list):
                logger.error("The graveyard file holds no list of runs; starting a new one.")
                return []

            runs = [run for run in data if _is_record(run)]
            if len(runs) < len(data):
                logger.warning("Skipped %d broken runs in the graveyard file.", len(data) - len(runs))
            return runs


        def save_runs(runs: list[RunRecord]) -> None:
            config.GRAVEYARD_PATH.parent.mkdir(parents=True, exist_ok=True)
            config.GRAVEYARD_PATH.write_text(json.dumps(runs, indent=2), encoding="utf-8")
        ```

        No file yet is the normal case on the first run, so `FileNotFoundError` returns an empty list quietly. `indent=2` makes the file readable by people.

        A file that people can read, people can also edit. Valid JSON is not always a list of runs: after an edit by hand, the file may hold `{}`, or a run without `"kills"`, and the hall of fame in the next exercise would crash the main menu. The graveyard is not essential, so a bad file must never stop the game. `load_runs()` checks the data where it enters the game, and the rest of the code can trust it:

        - The two arguments of `read_text()` accept what an editor may add to a file:
            - `"utf-8-sig"` skips the invisible mark (the BOM, byte order mark) that some editors, like the old Windows Notepad, write at the start of a UTF-8 file. `json` rejects that mark as a syntax error.
            - `errors="replace"` turns every byte that is not valid UTF-8 into the replacement character `�` instead of stopping. Such bytes appear when an editor saves an `ñ` or an `é` in another encoding.

            So reading never fails on them. If the JSON is broken as a result, `JSONDecodeError` handles it.
        - If the file holds no list, the game starts a new graveyard, as with broken JSON.
        - `_is_record()` keeps only the entries that are dictionaries with every field of `RunRecord`, each of the right type. `get_type_hints()` reads the fields and their types from the class itself, so the check always matches it.
        - The return type `TypeGuard[RunRecord]` tells the type checker that a value that passes the check is a `RunRecord`, so `runs` is a `list[RunRecord]`.

        In `game/game_states.py`, import the functions:

        ```diff
         from game.data.colors import Color
        +from game.graveyard import (  # Part-20. Exercise 1: Graveyard
        +    load_runs,
        +    make_record,
        +    save_runs,
        +)
         from game.message_log import MessageLog
        ```

        and add the run at the end of `GameOverState.on_enter()`:

        ```diff
                 else:
                     MessageLog.add_message(f"Morgue file saved as {path.name}.")
        +
        +        # Part-20. Exercise 1: Graveyard
        +        try:
        +            runs   = load_runs()
        +            record = make_record(self.engine)
        +            save_runs([*runs, record])
        +        except OSError:
        +            logger.exception("Failed to update the graveyard.")
        ```

        Each run adds about 200 bytes. A thousand runs make a file of 200 KB, so there is no reason to delete old entries.

2. **Hall of fame**:

    Show the five best runs in the main menu, under the menu panel. A win is better than any death; between two deaths, the deeper one is better; then more kills, then fewer turns. Draw won runs in gold.

    The graveyard file does not change at all: the hall of fame is just another way to look at it.

    ![The hall of fame in the main menu](images/part_20_hall_of_fame.png)

    ??? note "Reference implementation"
        The size goes to `game/data/config.py`, after `MORGUE_LAST_MESSAGES`:

        ```diff
         MORGUE_LAST_MESSAGES = 10

        +# Part-20. Exercise 2: Hall of fame
        +HALL_OF_FAME_SIZE = 5
        +
        ```

        The order is a sort key. In `game/graveyard.py`:

        ```python
        # Part-20. Exercise 2: Hall of fame
        def _score(run: RunRecord) -> tuple[bool, int, int, int]:
            # A win beats any death; then deeper is better, then more kills, then fewer turns
            return (run["won"], run["deepest_floor"], run["kills"], -run["turns"])


        # Part-20. Exercise 2: Hall of fame
        def best_runs(runs: list[RunRecord], count: int) -> list[RunRecord]:
            return sorted(runs, key=_score, reverse=True)[:count]
        ```

        Python compares tuples item by item: the second item matters only when the first ones are equal, and so on. `True` is greater than `False`, so wins come first after `reverse=True`. Turns are negated because fewer is better: `-500` is greater than `-900`.

        In `game/game_states.py`, add `best_runs` and `RunRecord` to the import:

        ```diff
         from game.graveyard import (  # Part-20. Exercise 1: Graveyard
        +    RunRecord,
        +    best_runs,  # Part-20. Exercise 2: Hall of fame
             load_runs,
        ```

        A function for one line of the list, just before `MainMenuState`:

        ```python
        # Part-20. Exercise 2: Hall of fame
        def _hall_of_fame_line(rank: int, run: RunRecord) -> str:
            return f"{rank}. {run['outcome']:<32} {run['kills']:>4} kills  {run['date']}"
        ```

        The menu reads the file once, when it is created. That happens at start-up and every time a run ends and the player goes back to the menu, so the list is always fresh:

        ```diff
             def __init__(self, author: str = "by caragones") -> None:
                 self.author = author
                 self._bg = Image.from_file(config.RES_DIR / "menu_background.png")
        +        # Part-20. Exercise 2: Hall of fame
        +        self.best_runs = best_runs(load_runs(), config.HALL_OF_FAME_SIZE)
        ```

        In `on_render()`, before the author credit:

        ```diff
        +        # Part-20. Exercise 2: Hall of fame
        +        if self.best_runs:
        +            self._render_hall_of_fame(console, y + height + 3)
        +
                 # Draw the author credit in the bottom-right corner
        ```

        And the panel, as a new method of `MainMenuState`:

        ```python
            # Part-20. Exercise 2: Hall of fame
            def _render_hall_of_fame(self, console: tcod.console.Console, y: int) -> None:
                lines = [_hall_of_fame_line(rank, run) for rank, run in enumerate(self.best_runs, start=1)]

                title  = " HALL OF FAME "
                width  = max(len(title) + 4, max(len(line) for line in lines) + 6)
                height = len(lines) + 4
                x      = (console.width - width) // 2

                _draw_panel(
                    console,
                    x,
                    y,
                    width,
                    height,
                    colors.MENU_ACCENT,
                    colors.MENU_ROW_BG,
                    shadow = False,
                )
                console.print(
                    x    = x + (width - len(title)) // 2,
                    y    = y,
                    text = title,
                    fg   = colors.MENU_TITLE,
                    bg   = colors.MENU_BG,
                )

                for i, (line, run) in enumerate(zip(lines, self.best_runs, strict=True)):
                    console.print(
                        x    = x + 3,
                        y    = y + 2 + i,
                        text = line,
                        fg   = colors.VICTORY_FRAME if run["won"] else colors.MENU_TEXT,
                    )
        ```

        `zip(..., strict=True)` walks the two lists together and raises an error if their lengths differ, which here would mean a bug.

3. **New records**:

    When a run beats the best deepest floor, the most kills or the most gold of every earlier run, say so on the final panel, in gold, under the outcome: *New record: most kills, most gold!* The first run ever has nothing to beat, so it sets no record.

    ![A new record on the game-over screen](images/part_20_new_record.png)

    ??? note "Reference implementation"
        In `game/graveyard.py`, add `Literal` to the `typing` import, and the records to check:

        ```python
        # Part-20. Exercise 3: New records
        RECORDS: list[tuple[Literal["deepest_floor", "kills", "gold"], str]] = [
            ("deepest_floor", "deepest floor"),
            ("kills",         "most kills"),
            ("gold",          "most gold"),
        ]


        # Part-20. Exercise 3: New records
        def new_records(record: RunRecord, runs: list[RunRecord]) -> list[str]:
            # With no earlier runs there is nothing to beat
            if not runs:
                return []

            return [
                label
                for key, label in RECORDS
                if record[key] > max(run[key] for run in runs)
            ]
        ```

        The `Literal` type tells the type checker that each key is one of the three names, so `record[key]` is an `int`. With a plain `str`, it could be any key of the `TypedDict`.

        In `game/game_states.py`, add `new_records` to the import:

        ```diff
             make_record,
        +    new_records,  # Part-20. Exercise 3: New records
             save_runs,
        ```

        The records must be computed *before* the new run is saved, or the run would be compared with itself. `on_enter()` keeps them for `on_render()`, so `GameOverState` needs an `__init__()`:

        ```diff
             CARD_GAP     = 2

        +    # Part-20. Exercise 3: New records
        +    def __init__(self, engine: Engine) -> None:
        +        super().__init__(engine)
        +        self.new_records: list[str] = []
        +
             def on_enter(self) -> None:
        ```

        ```diff
                     runs   = load_runs()
                     record = make_record(self.engine)
        +            self.new_records = new_records(record, runs)  # Part-20. Exercise 3: New records
                     save_runs([*runs, record])
        ```

        A color for the line, in `game/data/colors.py`:

        ```diff
         GAME_OVER_KILL_BAR  = Color(112,  26,  34)
        +NEW_RECORD          = Color(255, 215,  96)  # Part-20. Exercise 3: New records
        ```

        In `on_render()`, the line joins the size calculation:

        ```diff
                 hint      = f"{hint_key} {hint_text}"
        +        # Part-20. Exercise 3: New records
        +        records   = f"New record: {', '.join(self.new_records)}!" if self.new_records else ""
        ```

        ```diff
                     len(hint) + 6,
        +            len(records) + 6,  # Part-20. Exercise 3: New records
                     cards_width + 6,
                 )
                 height  = card_height + 9
        +        # Part-20. Exercise 3: New records
        +        if records:
        +            height += 1
        ```

        It takes the empty line under the outcome, and the cards move down by one:

        ```diff
        -        cards_x = x + (width - cards_width) // 2
        -        self._render_stats_card(console, cards_x, y + 5, card_height, stat_rows)
        +        cards_y = y + 5
        +        # Part-20. Exercise 3: New records
        +        if records:
        +            console.print(
        +                x         = console.width // 2,
        +                y         = y + 4,
        +                text      = records,
        +                fg        = colors.NEW_RECORD,
        +                alignment = tcod.constants.CENTER,
        +            )
        +            cards_y += 1
        +
        +        cards_x = x + (width - cards_width) // 2
        +        self._render_stats_card(console, cards_x, cards_y, card_height, stat_rows)
                 self._render_kills_card(
                     console,
                     cards_x + self.CARD_WIDTH + self.CARD_GAP,
        -            y + 5,
        +            cards_y,
                     card_height,
                     kills,
                 )
        ```

4. **Achievements**:

    Give the player a reward in the middle of the run: after the tenth troll, the log says *Achievement unlocked: Troll Hunter!* Add a few more, one per monster, and a Kingslayer for Grakh. Each achievement unlocks once per run, and the morgue file lists the ones the player earned.

    Be careful with the order of the messages: the achievement should appear *after* *The Troll is dead!*, not before.

    ![An achievement in the message log](images/part_20_achievement.png)

    ??? note "Reference implementation"
        The achievements are data. Create `game/data/achievements.py`:

        ```python
        # Part-20. Exercise 4: Achievements
        from __future__ import annotations

        from typing import NamedTuple


        class Achievement(NamedTuple):
            title: str
            monster: str
            kills: int
            description: str


        ACHIEVEMENTS = [
            Achievement("Orc Slayer",   "Orc",   20, "kill 20 orcs"),
            Achievement("Troll Hunter", "Troll", 10, "kill 10 trolls"),
            Achievement("Ghoul Warden", "Ghoul",  5, "kill 5 ghouls"),
            Achievement("Ogre Breaker", "Ogre",   5, "kill 5 ogres"),
            Achievement("Kingslayer",   "Grakh",  1, "defeat Grakh"),
        ]
        ```

        If you skipped Part 18 Exercise 2, you have no ghouls: remove the Ghoul Warden.

        `RunStats.record_kill()` knows the new count, so it can tell which achievements the kill unlocks. In `game/run_stats.py`:

        ```diff
         from typing import TYPE_CHECKING

        +from game.data.achievements import ACHIEVEMENTS  # Part-20. Exercise 4: Achievements
        +
         if TYPE_CHECKING:
        +    from game.data.achievements import Achievement  # Part-20. Exercise 4: Achievements
             from game.data.colors import Color
        ```

        ```diff
        -    def record_kill(self, victim: Actor) -> None:
        +    # Part-20. Exercise 4: Achievements
        +    def record_kill(self, victim: Actor) -> list[Achievement]:
                 self.kills[victim.name] += 1
                 self.kill_looks[victim.name] = (victim.char, victim.color)
        +
        +        # == instead of >=, so that each achievement unlocks only once
        +        return [
        +            achievement
        +            for achievement in ACHIEVEMENTS
        +            if achievement.monster == victim.name and self.kills[victim.name] == achievement.kills
        +        ]
        ```

        The count reaches 10 exactly once, so the eleventh troll unlocks nothing. No new attribute is needed to remember the unlocked achievements, so old save files keep working.

        `record_kill()` runs before `die()`, but the message must come after the death message. So `record_kill()` returns the achievements instead of announcing them, and `take_damage()` announces them after `die()`. In `game/entities/components/fighter.py`:

        ```diff
         if TYPE_CHECKING:
        +    from game.data.achievements import Achievement  # Part-20. Exercise 4: Achievements
             from game.entities.entity import Entity
        ```

        ```diff
                 if self.hp == 0:
                     # die() changes the glyph and color that record_kill() saves, so record the kill first
        +            unlocked: list[Achievement] = []  # Part-20. Exercise 4: Achievements
                     if (
                         isinstance(source, Actor)
                         and source is not self.entity
                         and source.run_stats is not None
                     ):
        -                source.run_stats.record_kill(self.entity)
        +                unlocked = source.run_stats.record_kill(self.entity)
                     if self.entity.run_stats is not None:
                         ...
                     self.die(source)
        +
        +            # Part-20. Exercise 4: Achievements
        +            for achievement in unlocked:
        +                MessageLog.add_message(
        +                    f"Achievement unlocked: {achievement.title}!",
        +                    colors.ACHIEVEMENT,
        +                )
        ```

        The color, in `game/data/colors.py`, after `WELCOME_TEXT`:

        ```diff
         WELCOME_TEXT        = Color( 32, 160, 255)
        +ACHIEVEMENT         = Color(224, 160, 255)  # Part-20. Exercise 4: Achievements
        ```

        The morgue file can compute the earned achievements from the kills, with `>=` this time. In `game/morgue.py`:

        ```diff
         from game.data import config
        +from game.data.achievements import ACHIEVEMENTS  # Part-20. Exercise 4: Achievements
         from game.message_log import MessageLog
        ```

        ```diff
             if kills:
                 kills.append(f"{stats.total_kills:4}  Total")

        +    # Part-20. Exercise 4: Achievements
        +    achievements = [
        +        f"{achievement.title}: {achievement.description}"
        +        for achievement in ACHIEVEMENTS
        +        if stats.kills[achievement.monster] >= achievement.kills
        +    ]
        +
        ```

        ```diff
                 *_section("Kills", kills or ["None"]),
        +        *_section("Achievements", achievements or ["None"]),  # Part-20. Exercise 4: Achievements
                 *_section("Inventory", inventory or ["Empty"]),
        ```

        These achievements last one run. Keeping them between runs, so a player unlocks each one only once in their life, would need a file like the graveyard. That is a good project for later.
