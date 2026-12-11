# Part 12b: An Ending

Our game can be lost, but it cannot be won. The player goes down, floor after floor, until a monster kills them. In this part we give the dungeon a bottom, a boss who lives there, and a prize that ends the run in victory.

---

## What You Will Build

By the end of this part, the dungeon has ten floors. The tenth is a single room with no way down, and Grakh waits in it. When Grakh dies, he drops the Durum. Picking it up wins the game: a golden victory screen appears over the map, and the save file is deleted, just as it is when the player dies.

## Learning goals

In this part we will:

- Give the dungeon a last floor, with its own generator
- Add Grakh, a boss that never appears on normal floors
- Let any monster drop items when it dies
- Run code when the player picks up a specific item, with an `on_pickup` callback
- Show a victory screen, written as a small subclass of the game-over screen

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [The last floor](#the-last-floor). You can come back here at any time, even after you finish the tutorial, when you know the game from the inside and some of these ideas will mean more.

### Why a roguelike needs a goal

Without a goal, going down has no meaning of its own. Each new floor is harder than the last, so the only question is *where* the player dies, never *whether*. Every run ends the same way, and the player knows it from the first step.

A goal changes the decisions. A lightning scroll found on floor 3 is no longer just "something to use when in trouble". The player starts to ask: *will I need this at the bottom?* Saving resources for one hard fight at the end is a new kind of choice, and the game had nothing like it before.

### How classic roguelikes end

Roguelikes have tried a few kinds of endings:

- **Retrieve an item.** In Rogue (1980), the Amulet of Yendor lies deep in the dungeon. NetHack kept the Amulet and added more steps after it.
- **Kill a final boss.** In Angband, the player must kill Sauron and then Morgoth, deep in the dungeon. Killing Morgoth is the win.
- **Escape with the item.** Taking the Amulet is not enough: in Rogue and in Brogue the player must also climb back to the surface with it.
- **Collect several pieces.** In Dungeon Crawl Stone Soup (DCSS), the player needs at least three runes to enter the Realm of Zot, where the Orb of Zot waits. Then they must escape with the Orb.

Our ending mixes the first two. Grakh guards the last floor; when he dies, he drops the Durum, and picking it up wins the game. The run ends at that moment, with no walk back to the surface. Climbing through ten floors that are already empty would add time, not decisions.

!!! info "Why a durum?"
    The classic treasure of a roguelike is an amulet or an orb, something magic and old. Ours is lunch. *Dürüm* is the Turkish word for "roll", the name of a wrap filled with grilled meat. After ten floors of orcs and trolls, it is a fair reward.

---

## The last floor

!!! info "Where you stand"
    This part starts from the end of Part 12. Some listings show lines from earlier exercises (marked with comments like `# Part-9. Exercise 1`). If you skipped an exercise, skip its lines too; each one is pointed out where it appears.

The dungeon needs a bottom. Add the number of floors and the size of the boss room to `game/data/config.py`, after the map generation settings:

```diff
 MAX_ROOMS             = 30
 ROOM_MIN_SIZE         = 7
 ROOM_MAX_SIZE         = 12

+# Final floor
+FINAL_FLOOR       = 10
+BOSS_ROOM_WIDTH   = 24
+BOSS_ROOM_HEIGHT  = 14
+
 # Procedural spawn limits: (floor_minimum, value), sorted by floor
```

Nine normal floors and the boss floor are enough for a full run that does not take an evening. If you want a longer game later, this is the only number to change, together with the spawn tables of Part 12 (they say what appears on each floor).

---

## Grakh

The boss is a normal `Actor`, like the orc and the troll. Only his numbers are different. First his sprite and color.

In `game/data/sprites.py`:

```diff
 OGRE    = "O"
 GHOUL   = "g"  # Part-12. Exercise 2: New monster: Ghoul
+GRAKH   = "G"
```

In `game/data/colors.py`:

```diff
 GHOUL               = Color(127, 191, 127)  # Part-12. Exercise 2: New monster: Ghoul
+GRAKH               = Color(160,  32,  32)
```

Now the template, in `game/entities/factories.py`. Put it after `item_chances` and before the stairs templates. Item templates will go just above Grakh soon, because he will carry one:

```python
# The boss lives only on the final floor, so it has no entry in monster_chances
grakh = Actor(
    char      = sprites.GRAKH,
    color     = colors.GRAKH,
    name      = "Grakh",
    ai        = HostileEnemy(),
    fighter   = Fighter(hp=110.0, defense=5.0, strength=10.0),
    # Part-8. Exercise 2: Backpack growing scroll
    inventory = Inventory(capacity=0, max_capacity=0),
    level     = Level(xp_given=500),
)
```

If you skipped Part 8 Exercise 2, write `Inventory(capacity=0)` as in your other monsters.

Grakh has no entry in `monster_chances`, so the random spawns of Part 12 never pick him. He appears in one place only, placed by hand.

!!! info "How strong is Grakh?"
    The player's level on floor 10 depends on how much they fought and explored; the table shows a few likely cases. It counts melee hits only, using the damage formula from Part 6 and the average effect of critical hits:

    | Player (strength / defense / HP) | Hits to kill Grakh | Hits to kill the player |
    |---|---|---|
    | Level 8, attacker (10 / 3 / 50) | 15 | 6 |
    | Level 9, balanced (8 / 4 / 90) | 21 | 12 |
    | Level 10, attacker (11 / 3 / 70) | 14 | 9 |
    | Level 10, defender (7 / 5 / 110) | 25 | 15 |

    In every row, Grakh needs fewer hits than the player does. A player who only uses melee loses. The way to win is the one the Background talks about: keep a few lightning, fireball or confusion scrolls for this fight.

!!! question "Isn't this the boring kind of enemy?"
    Yes. Part 12 ended by warning about enemies that are only bigger numbers, and Grakh is exactly that: an orc with more of everything. For now that is fine, because this part is about the ending, not about the boss. Later parts make him bigger than one tile and give him an attack the player can see coming.

---

## A floor with one room

The normal generator digs up to 30 rooms, fills them with the spawn tables, and puts the down stairs in the last one. The final floor needs none of that. It is one room, with the player and the up stairs at one end and Grakh at the other.

Add a new function to `game/map/map_generator.py`, just before `generate_dungeon()`:

```python
def generate_final_floor(
    map_width: int,
    map_height: int,
    player: Entity,
) -> GameMap:
    """Generate the boss floor: one room with the up stairs and the boss."""
    dungeon = GameMap(map_width, map_height, entities=[player])

    room = RectangularRoom(
        x      = (map_width  - config.BOSS_ROOM_WIDTH)  // 2,
        y      = (map_height - config.BOSS_ROOM_HEIGHT) // 2,
        width  = config.BOSS_ROOM_WIDTH,
        height = config.BOSS_ROOM_HEIGHT,
    )
    dungeon.tiles[room.inner] = tile_types.floor
    dungeon.mapped_tiles[room.outer] = True  # Part-9. Exercise 1: Scroll of mapping

    _, center_y = room.center
    start = (room.x1 + 2, center_y)
    player.place(*start, dungeon)
    dungeon.upstairs_location = start
    factories.up_stairs.spawn(dungeon, *start)

    factories.grakh.spawn(dungeon, room.x2 - 2, center_y)

    return dungeon
```

It reuses the pieces from Parts 3 and 11a: `RectangularRoom` for the shape, `inner` to dig it, and the same `upstairs_location` that `ascend_floor()` and `descend_floor()` already use. The room is centered on the map. The player starts two tiles from the left wall, and Grakh two tiles from the right wall, 20 tiles away. That is farther than the light of the torch, so the player steps into the room before they see him.

A few things are missing on purpose:

- **No down stairs.** There is nothing below.
- **No `place_entities()` call.** No random monsters and no items. Grakh is the only thing in the room.
- **No stairs guardian.** If you did Part 12 Exercise 1, its guardian lives inside `generate_dungeon()`, so this floor does not get one. It has no down stairs to guard anyway.
- **No exploration XP.** If you did Part 11 Exercise 2, `explorable_tiles` keeps its default of `0` here, and `award_exploration_xp()` returns early. Without that, the player would see the whole room at once and get the XP of four milestones for free, right before the fight.

If you skipped Part 9 Exercise 1, omit the `mapped_tiles` line.

Now `GameWorld.generate_floor()` must choose the generator. In `game/game_world.py`:

```diff
-from game.map.map_generator import generate_dungeon
+from game.data import config
+from game.map.map_generator import generate_dungeon, generate_final_floor
```

```diff
     def generate_floor(self) -> None:
         self.current_floor += 1
-        self.engine.game_map = generate_dungeon(
-            max_rooms     = self.max_rooms,
-            room_min_size = self.room_min_size,
-            room_max_size = self.room_max_size,
-            map_width     = self.map_width,
-            map_height    = self.map_height,
-            player        = self.engine.player,
-            seed          = self.seed + self.current_floor,
-            current_floor = self.current_floor,
-        )
-        self.floors.append(self.engine.game_map)
+        if self.current_floor == config.FINAL_FLOOR:
+            game_map = generate_final_floor(
+                map_width  = self.map_width,
+                map_height = self.map_height,
+                player     = self.engine.player,
+            )
+        else:
+            game_map = generate_dungeon(
+                max_rooms     = self.max_rooms,
+                room_min_size = self.room_min_size,
+                room_max_size = self.room_max_size,
+                map_width     = self.map_width,
+                map_height    = self.map_height,
+                player        = self.engine.player,
+                seed          = self.seed + self.current_floor,
+                current_floor = self.current_floor,
+            )
+
+        self.engine.game_map = game_map
+        self.floors.append(game_map)
```

Floor 9 still comes from `generate_dungeon()`, so it still has down stairs, and they lead to floor 10. Floor 10 has none, so the descent stops there. Nothing else changes: `descend_floor()` and `ascend_floor()` work with the `floors` list, and the boss floor is one more entry in it. The player can go back up to drink potions in peace, and Grakh is still waiting when they come down again.

!!! tip "Run it now"
    Ten floors are a long way to go just to look at one room. For testing, set `FINAL_FLOOR = 2` in `config.py`, start a new game, and take the first `>` you find. You arrive in a wide, empty room with the `<` under your feet. Walk to the right until Grakh appears. Go back to the `<` and up, then down again: the room is the same, and Grakh is wherever he was.

    Leave `FINAL_FLOOR = 2` for now; it makes the next tests faster. Testing with a shortcut like this is a normal habit in game development, as long as you remember to undo it.

---

## Monsters that drop loot

When Grakh dies, the Durum must fall on the floor next to him. This is the first monster that leaves something behind, but it will not be the last: a dead orc could drop a few coins, and a dead ogre its club. So we build it for any monster, not only for Grakh.

Each actor gets a list of items it drops when it dies. In `game/entities/entity.py`, add a parameter to `Actor.__init__()`:

```diff
         fighter: Fighter,
         inventory: Inventory,
         level: Level,
+        drops: list[Item] | None = None,
     ) -> None:
```

and store it at the end of `__init__()`:

```diff
         self.ai = ai
         if self.ai is not None:
             self.ai.entity = self

+        self.drops = drops if drops is not None else []
+
     @property
     def is_alive(self) -> bool:
```

!!! tip "Why `None` and not `[]`?"
    A default like `drops: list[Item] = []` looks simpler, but Python creates that list once, when it defines the function. Every actor built without `drops` would share the *same* list, and an item added to one would appear in all of them. Using `None` as the default and creating a new list inside the function avoids the trap. It is one of the best-known Python pitfalls, and it applies to any mutable default: lists, dicts and sets.

Where does the item go? On a free tile next to the dead monster, so the player can see it. A tile is free if the player can walk on it and nothing is on it: no actor, no item, no stairs, no corpse. Add this method to `GameMap` in `game/map/game_map.py`, before `get_blocking_entity_at()`:

```python
    def free_tiles_around(self, x: int, y: int) -> list[tuple[int, int]]:
        """The walkable tiles next to (x, y) that hold no entity at all."""
        occupied = {(entity.x, entity.y) for entity in self.entities}
        return [
            (x + dx, y + dy)
            for dx in (-1, 0, 1)
            for dy in (-1, 0, 1)
            if (dx, dy) != (0, 0)
            and self.is_walkable(x + dx, y + dy)
            and (x + dx, y + dy) not in occupied
        ]
```

The two `for` lines visit the eight neighbors and the center; `(dx, dy) != (0, 0)` removes the center. Building the `occupied` set first means we look at the entities once, not once per neighbor.

The drop writes a message in its own color. Add it to `game/data/colors.py`, next to `CORPSE`:

```diff
 CORPSE              = Color(191,   0,   0)
+LOOT                = Color(220, 170,  80)
```

Now the drop itself, in `Fighter.die()` (`game/entities/components/fighter.py`). The new `drop_loot()` method puts each item on a random free tile, or under the corpse if every neighbor is taken:

```diff
-from random import random
+from random import choice, random
 from typing import TYPE_CHECKING

 from game.data import colors, config, sprites
 from game.entities.components.base_component import ActorComponent
 from game.entities.render_order import RenderOrder
+from game.map.game_map import GameMap
 from game.message_log import MessageLog
```

```diff
         self.entity.name            = f"remains of {self.entity.name}"
         self.entity.render_order    = RenderOrder.CORPSE

+        self.drop_loot()
+
+    def drop_loot(self) -> None:
+        game_map = self.entity.owner
+        assert isinstance(game_map, GameMap)
+
+        for item in self.entity.drops:
+            free_tiles = game_map.free_tiles_around(self.entity.x, self.entity.y)
+            x, y = choice(free_tiles) if free_tiles else (self.entity.x, self.entity.y)
+            item.spawn(game_map, x, y)
+            MessageLog.add_message(f"The {item.name} falls to the ground.", colors.LOOT)
```

The `random` import comes from Part 6 Exercise 2 (critical hits). If you skipped it, the line to add is just `from random import choice`.

The free tiles are computed again for every item, because each item we spawn takes a tile. `item.spawn()` makes a copy of the template, as it does for every other item, so the same `drops` list can be used by every orc in the dungeon.

`self.entity.owner` is the map the actor stands on. Its type allows an `Inventory` too, so the `assert` tells the type checker (and the reader) that an actor who dies is always on a map.

Dropping loot breaks one older piece of code: the fireball. `FireballDamageConsumable.activate()` loops over `engine.game_map.actors`, which reads the map's `entities` set while the loop runs. If the fireball kills a monster that has drops, `drop_loot()` adds an item to that set in the middle of the loop, and Python stops with `RuntimeError: Set changed size during iteration`. Loop over a copy instead, in `game/entities/components/consumable.py`:

```diff
         targets_hit = False
-        for actor in engine.game_map.actors:
+        for actor in list(engine.game_map.actors):
             weight = float(target_area[actor.x, actor.y])
```

`list()` collects all the actors before the first one takes damage, so the items that fall during the loop do not disturb it. The lightning and drain scrolls need no change: they hit a single target, after their loop ends.

---

## The Durum

The Durum is an item, so it needs a sprite and a color. In `game/data/sprites.py`, after the scrolls:

```diff
 TELEPORT_SCROLL  = "~"  # Part-9. Exercise 3: Teleport scroll

+DURUM = "&"
+
 # Stairs
```

In `game/data/colors.py`, with the other items:

```diff
 CHEST               = Color(180, 128,  40)  # Part-5. Exercise 3: Passive blocking entities
+DURUM               = Color(220, 170,  80)
```

Every item needs a consumable, and a durum is food, so `HealingConsumable` fits. The player will never get to eat it, though: picking it up ends the run. Add the template to `game/entities/factories.py`, just above `grakh`, and give Grakh his loot:

```diff
+durum = Item(
+    char       = sprites.DURUM,
+    color      = colors.DURUM,
+    name       = "Durum",
+    consumable = HealingConsumable(amount=10.0),
+    # Part-8. Exercise 3: Persistent item keys
+    key        = None,
+)
+
 # The boss lives only on the final floor, so it has no entry in monster_chances
 grakh = Actor(
     ...
     level     = Level(xp_given=500),
+    drops     = [durum],
 )
```

If you skipped Part 8 Exercise 3, omit the `key` line.

!!! tip "Run it now"
    To test the drop without a long fight, give Grakh `hp=1.0` for a moment. With `FINAL_FLOOR = 2`, go down, find Grakh and hit him once. The log says *The Grakh is dead!* and then *The Durum falls to the ground.*, and a golden `&` lies on a tile next to his corpse. You can pick it up like any other item. Nothing else happens yet: that is the next step.

    Try it a few times: the Durum can land on any free side of the corpse, never on the corpse itself.

---

## Picking up the Durum wins

Now the important part: picking up *this* item must end the game. We could check the item's name in `PickupAction`, but then the action would need to know about every special item in the game. A more general tool is a **callback**: a function stored in the item and called when the player picks it up. You used callbacks for targeting in Part 9a. Most items have none; the Durum has one that wins the game. A cursed amulet could have one that summons a monster.

In `game/entities/entity.py`, add the parameter and the attribute to `Item`:

```diff
 import copy
 import math
+from collections.abc import Callable
 from enum import Enum, auto
 from typing import TYPE_CHECKING
```

```diff
 if TYPE_CHECKING:
     import tcod.event

+    from game.engine import Engine
     from game.entities.components.ai import BaseAI
```

```diff
         consumable: Consumable,
         # Part-8. Exercise 3: Persistent item keys
         key: tcod.event.KeySym | None,
+        on_pickup: Callable[[Engine], None] | None = None,
     ) -> None:
```

```diff
         # Part-8. Exercise 3: Persistent item keys
         self.key = key

+        self.on_pickup = on_pickup
+
```

`Callable[[Engine], None]` means "a function that takes the engine and returns nothing". The engine is the right argument: from it, a callback can reach the player, the map, the message log and the game world.

`PickupAction` (`game/actions.py`) calls it after a normal pickup:

```diff
                 MessageLog.add_message(f"You picked up the {item.name}!")

                 # Part-8. Exercise 3: Persistent item keys
                 if item.key is not None:
                     # Part-8. Exercise 4: Item hotkey constants and key_label
                     MessageLog.add_message(f"Press {key_label(item.key)} to use it.")
+
+                if item.on_pickup is not None:
+                    item.on_pickup(engine)
                 return
```

The callback runs only if the item really went into the inventory. With a full inventory, the pickup fails with *Your inventory is full.* as it always did. The player drops something and tries again.

What does the Durum's callback do? It cannot return a new game state: actions do not do that, `handle_events()` does. So it sets a flag on the engine, and `handle_events()` reads the flag at the end of the turn, the same way it reads `player.is_alive`. In `game/engine.py`, at the end of `Engine.__init__()`:

```diff
         # Part-1. Exercise 3: Add a wait action
         self.turn_count    = 0

+        self.won = False
+
```

If you skipped Part 1 Exercise 3, add `self.won = False` as the last line of `__init__()`.

Now the callback and the Durum's link to it, in `game/entities/factories.py`. The function needs the `Engine` type, which `factories.py` imports only for type checking:

```diff
 from __future__ import annotations

+from typing import TYPE_CHECKING
+
 from game.data import colors, config, keys, sprites
```

```diff
 from game.entities.entity import (
     Actor,
     Item,
     Stairs,
     StairsDirection,
 )
+
+if TYPE_CHECKING:
+    from game.engine import Engine
```

```diff
+# pickle saves a function by its module and name, so on_pickup callbacks must
+# be module-level functions: a lambda would make the game impossible to save
+def win_game(engine: Engine) -> None:
+    engine.won = True
+
+
 durum = Item(
     ...
     key        = None,
+    on_pickup  = win_game,
 )
```

!!! warning "Callbacks in a save file"
    The Durum is saved with the rest of the map when the player presses Esc on floor 10. Its `on_pickup` is saved too. pickle cannot save the *code* of a function; it saves its module and name (`game.entities.factories.win_game`) and finds the function again by that name when it loads. That works for a function defined at the top level of a module.

    A lambda has no name to look up, so `on_pickup=lambda engine: ...` would make every save on floor 10 fail. The callbacks of Part 9a are lambdas, but they live in a targeting screen that is never saved. Keep this rule for anything you store in a game object: functions yes, lambdas no.

---

## The victory screen

The victory screen looks like the game-over screen with other words and other colors. Part 7 prepared for this: `GameOverState` keeps its title and colors in class variables, so a subclass can change them. The message is still written inside `on_render()`, so move it to a class variable too. In `game/game_states.py`:

```diff
 class GameOverState(GameState):
-    TITLE    = "GAME OVER"
-    FG_COLOR = colors.GAME_OVER_FRAME
-    BG_COLOR = colors.GAME_OVER_PANEL_BG
+    TITLE        = "GAME OVER"
+    MESSAGE      = "The dungeon claims another adventurer"
+    FG_COLOR     = colors.GAME_OVER_FRAME
+    BG_COLOR     = colors.GAME_OVER_PANEL_BG
```

```diff
         title   = f" {self.TITLE} "
-        message = "The dungeon claims another adventurer"
+        message = self.MESSAGE
```

(The wider alignment leaves room for `ROW_BG_COLOR`, which the note below adds if you did Part 10b Exercise 2.)

The victory screen needs its own colors. Add them to `game/data/colors.py`, after the game-over colors:

```diff
 GAME_OVER_ROW_BG    = Color( 64,  12,  16)  # Part-10. Exercise 2: Record a graveyard file

+# Victory screen colors
+VICTORY_FRAME       = Color(255, 210,  80)
+VICTORY_PANEL_BG    = Color( 36,  28,   4)
+
```

Then add `VictoryState` right after `GameOverState`:

```python
class VictoryState(GameOverState):
    TITLE        = "VICTORY"
    MESSAGE      = "The Durum is yours. You beat the dungeon!"
    FG_COLOR     = colors.VICTORY_FRAME
    BG_COLOR     = colors.VICTORY_PANEL_BG
```

That is the whole class. Everything else comes from `GameOverState`: the dimmed map, the framed panel, the key that quits, and `on_enter()`, which deletes the save file (Part 10b). A won run must not be continued from the menu any more than a lost one.

!!! note "If you did Part 10b Exercise 2"
    Your game-over panel draws a row of stats on `colors.GAME_OVER_ROW_BG`, which is dark red and looks wrong on a golden panel. Make the row color a class variable too, next to the others:

    ```diff
         BG_COLOR     = colors.GAME_OVER_PANEL_BG
    +    ROW_BG_COLOR = colors.GAME_OVER_ROW_BG  # Part-10. Exercise 2: Record a graveyard file
    ```

    In `on_render()`, replace both `colors.GAME_OVER_ROW_BG` with `self.ROW_BG_COLOR`. In `VictoryState`, add `ROW_BG_COLOR = colors.VICTORY_ROW_BG`, and in `colors.py` add `VICTORY_ROW_BG = Color( 64,  50,  10)` under the victory colors. The name matches the `ROW_BG_COLOR` of the inventory overlays.

    The graveyard file records a victory like any other run. A later part turns that record into a proper run summary.

Last, `GameState.handle_events()` checks the flag right after the death check:

```diff
             if not self.engine.player.is_alive:
                 new_state = GameOverState(self.engine)
                 new_state.on_enter()
                 return new_state

+            if self.engine.won:
+                new_state = VictoryState(self.engine)
+                new_state.on_enter()
+                return new_state
+
             if self.engine.player.level.requires_level_up:
                 return LevelUpState(self.engine)
```

Death comes first: if the player picks up the Durum and dies in the same turn, the run is lost. On floor 10 that cannot happen, because Grakh is already dead, but the order makes the rule clear in the code.

!!! warning "Old save files break"
    This part adds attributes: `won` on the engine, `drops` on actors and `on_pickup` on items. A save from Part 12 loads, but the saved objects do not have them, and the game crashes with an `AttributeError` on the first turn.

    Delete `savegames/savegame.sav` before testing, as in Part 11b.

!!! tip "Run it now"
    With `FINAL_FLOOR = 2` and Grakh at `hp=1.0`, go down, kill Grakh and pick up the Durum. The map dims and a golden **VICTORY** panel appears. Quit, start the game again: the menu has no *Continue*, because the save is gone.

    Now try it with a full inventory. The pickup fails with the usual message. Step to another tile, drop any item there, go back to the Durum and pick it up again: you win. (If you drop the item on the Durum's tile, the next pickup may take that item instead of the Durum.)

    When it all works, put back `FINAL_FLOOR = 10` and `hp=110.0`. Then play a real run. Grakh is hard on purpose: keep a few scrolls for him.

---

## Testing your work

Run the game with `uv run main.py` (or `python main.py`). For the first six checks, `FINAL_FLOOR = 2` saves time; for the last one, use the real value:

- [ ] The final floor is one room, with the `<` under the player and Grakh at the far end
- [ ] The final floor has no `>`, no random monsters and no items
- [ ] Going up and coming back down returns to the same room, with Grakh where he was
- [ ] When Grakh dies, the Durum appears on a free tile next to his corpse
- [ ] Picking up the Durum shows the victory screen; with a full inventory it fails until you drop something
- [ ] After a victory, the main menu has no *Continue*
- [ ] With `FINAL_FLOOR = 10`, floors 1 to 9 play as in Part 12, and the `>` of floor 9 leads to Grakh

---

## Summary

The game has an ending. Key additions:

- **`FINAL_FLOOR`** and **`generate_final_floor()`**: one room, the up stairs and the boss; `GameWorld` picks the generator by floor
- **Grakh**: a boss template with no entry in the spawn tables
- **`Actor.drops`** and **`GameMap.free_tiles_around()`**: any monster can drop items next to its corpse when it dies
- **`Item.on_pickup`**: a callback that runs when the player picks up the item; callbacks stored in game objects must be module-level functions, so pickle can save them
- **`VictoryState`**: a subclass of `GameOverState` that only changes four class variables; `GameOverState` now keeps its message in one too

**Local Class Diagram**:

![classes](images/classes/part12b_local_classes.png)

**File structure**:

```text
main.py
game/
├── __init__.py
├── actions.py                  ← modified
├── engine.py                   ← modified
├── exceptions.py
├── game_world.py               ← modified
├── hud.py
├── game_states.py              ← modified
├── message_log.py
├── setup_game.py
├── data/
│   ├── __init__.py
│   ├── colors.py               ← modified
│   ├── config.py               ← modified
│   ├── keys.py
│   └── sprites.py              ← modified
├── entities/
│   ├── __init__.py
│   ├── entity.py               ← modified
│   ├── factories.py            ← modified
│   ├── render_order.py
│   └── components/
│       ├── __init__.py
│       ├── ai.py
│       ├── base_component.py
│       ├── consumable.py       ← modified
│       ├── fighter.py          ← modified
│       ├── inventory.py
│       └── level.py
└── map/
    ├── __init__.py
    ├── game_map.py             ← modified
    ├── tile_types.py
    └── map_generator.py        ← modified
```

---

## Exercises

The next parts assume you did these exercises. Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in, and when a later part builds on an exercise, it points out the code that comes from it.

1. **Final floor warning**:

    Arriving on floor 10 looks like arriving on any other floor. Show a message when the player first steps down onto it, so they know what waits there. Where in the code does the game already know that the player just went down?

    ??? note "Reference implementation"
        `TakeStairsAction` (`game/actions.py`) handles the descent. After `descend_floor()`, the game world already shows the new floor number:

        ```diff
                     engine.game_world.descend_floor()
                     MessageLog.add_message("You descend the staircase.", colors.DESCEND)
        +
        +            # Part-12b. Exercise 1: Final floor warning
        +            if engine.game_world.current_floor == config.FINAL_FLOOR:
        +                MessageLog.add_message(
        +                    "A smell of grilled meat fills the air. Grakh is waiting.",
        +                    colors.FINAL_FLOOR_WARNING,
        +                )
                     return
        ```

        And the color, in `game/data/colors.py`, after `LOOT`:

        ```diff
         LOOT                = Color(220, 170,  80)
        +FINAL_FLOOR_WARNING = Color(255, 128,  64)  # Part-12b. Exercise 1: Final floor warning
        ```

        The message appears every time the player goes down to floor 10, not only the first time. That is a fair reminder after a trip up to heal.

2. **Final floor label**:

    The HUD shows `Floor: 10` on the last floor, like any other number. Show `Final floor` instead, so the player knows there is nothing deeper.

    ??? note "Reference implementation"
        In `render_dungeon_level()` (`game/hud.py`):

        ```diff
         def render_dungeon_level(
             console: Console,
             dungeon_floor: int,
             y: int = 44,
         ) -> None:
        +    # Part-12b. Exercise 2: Final floor label
        +    if dungeon_floor == config.FINAL_FLOOR:
        +        text = "Final floor"
        +    else:
        +        text = f"Floor: {dungeon_floor}"
        +
             console.print(
                 x    = 0,
                 y    = y,
        -        text = f"Floor: {dungeon_floor}",
        +        text = text,
                 fg   = colors.FLOOR,
             )
        ```

        `hud.py` already imports `config` for the bar widths.
