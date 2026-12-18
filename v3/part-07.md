# Part 7: Combat

## What You Will Build

By the end of this part, the player and enemies will have hit points, deal melee damage, die when reduced to zero HP, and leave corpses behind in the dungeon.

## Learning goals

In this part we will:

- Move the entity code into a new `game/entities/` package
- Add a `Fighter` component that owns HP, defense, and attack
- Introduce the `Actor` class as an entity that can fight and can have AI
- Calculate damage and print combat messages
- Handle death: change appearance, remove blocking, disable AI
- Choose which entity is drawn on top when several share a tile
- Lock input after the player dies

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [Reorganizing into `game/entities/`](#reorganizing-into-gameentities). You can come back here at any time, even after you finish the tutorial, when you know the game from the inside and some of these ideas will mean more.

### Why HP lives in a component

We could add `hp`, `defense`, and `attack` directly to `Entity`. But then every entity (items, doors, corpses, stairs) would carry fields they never use.

Components keep combat data separate from the base `Entity`. In this part, entities that can fight become `Actor` instances, and each `Actor` owns a `Fighter` component. Items, doors, and other passive entities stay as plain `Entity` objects without combat data.

!!! info "Design decision: Fighter component + Actor subclass"
    This is *composition over inheritance*: we build an object from small parts instead of from a deep class tree. The alternative is an `Actor` base class with HP and a separate `Item` hierarchy with its own data: two parallel class trees that become more different over time.

    We keep one `Entity` base class and add `Actor` only as a small subclass that groups the components needed to fight. A new system (a `Poisoned` status, a `Trader` component) is then a new component class, not a change to the class hierarchy.

    Larger projects often remove the entity class hierarchy completely and use an entity-component-system (ECS) library such as [tcod-ecs](https://github.com/HexDecimal/python-tcod-ecs). There, an entity is only an ID, and every capability, including position and HP, is a component. That choice is worth it when a project has many more entity types, and many more systems that touch all of them, than we have here. For this tutorial, `Entity`/`Actor` plus components is the simpler choice.

!!! info "Pattern: Component"
    `Fighter` and `AI` are *components*: interchangeable behaviors attached to entities at construction time. The entity does not inherit capabilities; it delegates to them. This keeps the base `Entity` small and lets new systems be added as new component classes without touching the entity hierarchy. `Inventory` joins this same pattern in Part 9.

    → [Game Programming Patterns: Component](https://gameprogrammingpatterns.com/component.html)

### Choosing a damage formula

The obvious formula for melee damage is `attack - defense`: subtract one stat from the other. It is easy to read, but it has a design problem. When `defense` reaches `attack`, every hit deals exactly `0`, permanently.

For example, armor arrives in a later part. A troll with `attack = 3` against a player whose `defense` has grown to `3` or more cannot hurt that player at all: not weaker, not risky, just harmless. Once a pair of fighters reaches that point, the troll is no threat for the rest of the game.

This tutorial uses a formula where defense reduces damage as a ratio of the attacker's own power, instead of a flat amount subtracted from it:

```text
damage = attack² / (attack + defense)
```

The idea: instead of asking "how much defense do you have", it asks "how much defense do you have *relative to what is hitting you*". A `defense` of `2` barely matters against an attacker with `attack = 20`, but clearly reduces a hit from an attacker with `attack = 3`. Defense still matters, but it never blocks every hit: as long as `attack > 0`, defense can make the result smaller and smaller, but never zero.

With this chapter's numbers, the two formulas mostly agree, but the difference already shows:

| Matchup | Linear (`attack - defense`) | New (`attack² / (attack + defense)`) |
| --- | ---: | ---: |
| Player → Orc | `6 - 1 = 5` | `36 / 7 ≈ 5.1` |
| Player → Troll | `6 - 0 = 6` | `36 / 6 = 6.0` |
| Orc → Player | `4 - 2 = 2` | `16 / 6 ≈ 2.7` |
| Troll → Player | `3 - 2 = 1` | `9 / 5 = 1.8` |

If you want the full comparison (a third, simpler-to-tune variant, plus rounding rules, minimum damage, critical hits, and more), see [Appendix 1: Damage Formulas](append-1.md).

---

## Reorganizing into `game/entities/`

Before we write any components, we move the entity-related modules into their own package. The entity system grows in this part (base classes, render order, components, factories), and keeping those files together makes the project easier to navigate.

From this part on, everything that defines what entities *are* lives under `game/entities/`:

```text
game/entities/
├── entity.py          ← was game/entity.py
├── render_order.py    ← new this part
├── factories.py       ← was game/entity_factories.py
└── components/
    ├── base_component.py ← new this part
    ├── ai.py
    └── fighter.py        ← new this part
```

Move `game/entity.py` to `game/entities/entity.py` and `game/entity_factories.py` to `game/entities/factories.py` (the `entity_` prefix is redundant inside `entities/`). The `game/components/` folder also moves to `game/entities/components/`, together with the `__init__.py` it got in Part 6. Create an empty `game/entities/__init__.py` so Python treats the new folder as a package.

All code blocks in this part already use the new paths. Some of the moved imports run every time the game starts, so we fix those files right now: `main.py`, `map_generator.py`, `factories.py`, and `engine.py`. The other files that still mention `game.entity` or `game.components` (`actions.py`, `game_map.py`, `ai.py`, and `entity.py` itself) only use them for type checking, so we fix their import lines as we reach those files below.

Update `main.py`:

```diff
-from game import entity_factories
 from game.engine import Engine
+from game.entities import factories
 from game.map.map_generator import generate_dungeon
 ...
-    player = copy.deepcopy(entity_factories.player)
+    player = copy.deepcopy(factories.player)
```

Update the imports at the top of `game/map/map_generator.py`:

```diff
-from game import entity_factories
-from game.entity import Entity
+from game.entities import factories
+from game.entities.entity import Entity
 from game.map import tile_types
```

`entity_factories` renamed to `factories` too, so update every call site in `place_entities`:

```diff
         if not any(entity.x == x and entity.y == y for entity in dungeon.entities):
             if rng.random() < 0.8:  # 80% chance of troll
-                entity_factories.troll.spawn(dungeon, x, y)
+                factories.troll.spawn(dungeon, x, y)

             else:
-                entity_factories.orc.spawn(dungeon, x, y)
+                factories.orc.spawn(dungeon, x, y)
```

!!! tip "If you completed the Part 5 exercises"
    Rename `entity_factories` to `factories` in that code too, wherever you spawn from the weighted table (Exercise 2) or the chest template (Exercise 3).

`game/entities/factories.py` itself imports the moved modules at the top level. We change the templates later in this part; for now, only fix the import paths:

```diff
-from game.components.ai import HostileEnemy
 from game.data import colors, sprites
-from game.entity import Entity
+from game.entities.components.ai import HostileEnemy
+from game.entities.entity import Entity
```

`game/engine.py` also imports `Entity` at the top level (not inside `TYPE_CHECKING`, so it runs every time the game starts). Fix its path now too, even though the rest of that file is not touched until later in this part:

```diff
-from game.entity import Entity
+from game.entities.entity import Entity
```

!!! tip "Run it now"
    If you run the game at this point, you can check that nothing has changed: same dungeon, same player and enemies, same combat-free bumping into orcs and trolls as at the end of Part 6. That is exactly what success looks like here. So far this part was a *refactor*: it moved files and fixed the imports that pointed at them, without changing what the code does.

    If you get a `ModuleNotFoundError` instead, it is almost certainly a leftover `game.entity`, `game.entity_factories`, or `game.components` import somewhere outside the four files above; the traceback tells you exactly which file and line to fix.

---

## BaseComponent

Create `game/entities/components/base_component.py`:

```python
from __future__ import annotations

from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from game.entities.entity import Entity


class BaseComponent:
    entity: Entity  # set by the owning Entity after creation
```

This is a small base class. Its only purpose is to give type checkers a common parent for components and to document the `entity` back-reference that every component will have set on it.

---

## Updating BaseAI

In Part 6, `BaseAI` was a plain class. Now that AI is a component with an owner, make it inherit from `BaseComponent` before we wire it into `Actor`.

Update `game/entities/components/ai.py`:

```diff
 from typing import TYPE_CHECKING

 import numpy as np
 import tcod

 from game.actions import BumpAction, MovementAction
+from game.entities.components.base_component import BaseComponent

 if TYPE_CHECKING:
     from game.engine import Engine
-    from game.entity import Entity
+    from game.entities.entity import Entity


-class BaseAI:
+class BaseAI(BaseComponent):

     def perform(self, engine: Engine, entity: Entity) -> None:
         raise NotImplementedError()
```

From this point on, AI follows the same component convention as `Fighter`: the owning actor will set the component's `entity` back-reference when it is assembled. That keeps component code independent from how entities are stored in the map.

---

## Adding corpse constants

Dead enemies will turn into a `%` glyph in dark red. Following our convention from Part 5, add those values to the data package.

Extend `game/data/sprites.py` in the entity sprites section:

```diff
 PLAYER  = "@"
 ORC     = "o"
 TROLL   = "T"
+
+CORPSE  = "%"
```

Extend `game/data/colors.py` in the entity colors section:

```diff
 PLAYER             = Color(255, 255, 255)
 ORC                = Color( 63, 127,  63)
 TROLL              = Color(  0, 127,   0)
+
+CORPSE             = Color(191,   0,   0)
```

If you completed the chest exercise in Part 5 and already added `CHEST` sprite/color lines, keep them. We are only adding the corpse values here.

---

## Render order

When multiple entities occupy the same tile (for example, a corpse and a live enemy), we need to control which one appears on top.

Create `game/entities/render_order.py`:

```python
from __future__ import annotations

from enum import Enum, auto


class RenderOrder(Enum):
    CORPSE  = auto()
    ITEM    = auto()
    ACTOR   = auto()
    UNKNOWN = auto()
```

`Enum` gives each category a name, and `auto()` numbers them in the order they are written, starting at 1. Higher enum values render last (on top). `ACTOR` > `ITEM` > `CORPSE`, so living entities always appear above items and corpses on the same tile. `UNKNOWN` renders last of all: it is the default for plain entities that have not been assigned a specific category yet, making them visible instead of accidentally hiding them.

---

## Adding render_order to Entity

Before we introduce combat entities, every entity needs to know where it belongs in the drawing order. A chest, corpse, item, actor, or future staircase may all share a tile, so render order is a general `Entity` concern, not just an `Actor` concern.

Update `game/entities/entity.py`. `render_order: RenderOrder` is now the longest parameter, so realign the `=` of the others; the diff shows them already aligned:

```diff
 from game.data import colors, sprites
 from game.data.colors import Color
+from game.entities.render_order import RenderOrder

 if TYPE_CHECKING:
-    from game.components.ai import BaseAI
+    from game.entities.components.ai import BaseAI
     from game.map.game_map import GameMap


 class Entity:

     def __init__(
         self,
         x: int                    = 0,
         y: int                    = 0,
         char: str                 = sprites.UNKNOWN,
         color: Color              = colors.DEFAULT_FG,
         name: str                 = "<unnamed>",    # Part-2. Exercise 1: Add names to entities
         stays_visible: bool       = False,          # Part-4. Exercise 3: Remember a discovered marker
         blocks_movement: bool     = False,
+        render_order: RenderOrder = RenderOrder.UNKNOWN,
         ai: BaseAI | None         = None,
     ) -> None:
         self.x               = x
         self.y               = y
         self.char            = char
         self.color           = color
         self.name            = name             # Part-2. Exercise 1: Add names to entities
         self.stays_visible   = stays_visible    # Part-4. Exercise 3: Remember a discovered marker
         self.blocks_movement = blocks_movement
+        self.render_order    = render_order
         self.ai              = ai
```

The default value for `render_order` is `UNKNOWN` because plain `Entity` objects have not declared what kind of thing they are yet. Rendering them last is a useful debugging default: if you forgot to assign a more specific order, the entity stays visible instead of being hidden under actors or corpses. Specialized classes and factories should still pass a deliberate render order when they know one.

---

## The Fighter component

Create `game/entities/components/fighter.py`:

```python
from __future__ import annotations

from game.data import colors, sprites
from game.entities.components.base_component import BaseComponent
from game.entities.render_order import RenderOrder


class Fighter(BaseComponent):

    def __init__(self, hp: float, defense: float, attack: float) -> None:
        self.max_hp       = float(hp)
        self._hp: float   = float(hp)
        self.defense      = float(defense)
        self.attack       = float(attack)

    @property
    def hp(self) -> float:
        return self._hp

    @hp.setter
    def hp(self, value: float) -> None:
        self._hp = max(0.0, min(value, self.max_hp))
        if self._hp == 0:
            self.die()

    def die(self) -> None:
        # Differentiate the message: the player gets a second-person line, enemies the third-person one
        if self.entity.ai:
            death_message = f"The {self.entity.name} is dead!"
        else:
            death_message = "You died!"
        print(death_message)

        self.entity.char            = sprites.CORPSE
        self.entity.color           = colors.CORPSE
        self.entity.blocks_movement = False
        self.entity.ai              = None
        self.entity.render_order    = RenderOrder.CORPSE
```

!!! question "What does `@hp.setter` do?"
    `@property` lets us read `fighter.hp` like a normal attribute even though it calls the `hp()` method. `@hp.setter` defines what happens when code assigns to that same property, like `fighter.hp -= damage`. The setter clamps the value between `0` and `max_hp`, stores it in the private backing field `_hp`, and triggers `die()` when HP reaches zero. We use `_hp` inside the setter because assigning to `self.hp` there would call the setter again forever.

    A setter that triggers `die()` is a hidden side effect: assigning to `fighter.hp` can change the entity, kill it, and print a message, and none of that is visible at the call site.

    Some teams do not allow this and require an explicit call instead, like `take_damage()` or `apply_death()`. We accept the hidden trigger here because it makes the rule "HP 0 means dead" impossible to skip: every code path that reduces HP, now or in the future, always runs the death handling. Part 8 adds the explicit verb anyway, `take_damage()`, so call sites read clearly while the setter still guarantees the invariant underneath.

With that in place, combat code can reduce HP directly and let the component handle the consequences.

!!! info "Player and enemies share the same death path"
    `die()` runs for both the player and enemies: same visual change (a red `%`), same render order. The only difference is the message (`"You died!"` vs `"The Orc is dead!"`), which we pick by checking `self.entity.ai`: the player has no AI, enemies do.

    In Part 8 this becomes `self.entity.ai is None`, the same idea written explicitly, and each branch gets its own message color.

    If you ever add an AI that controls the player (a "possession" scroll, an autopilot mode), this check stops working and needs to identify the player some other way.

---

## The Actor class

Entities that fight (player, enemies) share a common profile: they have a `Fighter` component, an optional `AI` component, and they block movement by default. We give this combination a name.

Now add `Actor` below `Entity` in `game/entities/entity.py`. First extend the `TYPE_CHECKING` imports:

```diff
 if TYPE_CHECKING:
     from game.entities.components.ai import BaseAI
+    from game.entities.components.fighter import Fighter
     from game.map.game_map import GameMap
```

Then add the class at the end of the file, after `Entity.move()`:

```diff
     def move(self, dx: int, dy: int) -> None:
         self.x += dx
         self.y += dy
+
+
+class Actor(Entity):
+    """An entity that can fight: has a Fighter component and optional AI."""
+
+    def __init__(
+        self,
+        *,
+        x: int            = 0,
+        y: int            = 0,
+        char: str         = sprites.UNKNOWN,
+        color: Color      = colors.DEFAULT_FG,
+        name: str         = "<unnamed>",
+        ai: BaseAI | None = None,
+        fighter: Fighter,
+    ) -> None:
+        super().__init__(
+            x               = x,
+            y               = y,
+            char            = char,
+            color           = color,
+            name            = name,
+            blocks_movement = True,
+            render_order    = RenderOrder.ACTOR,
+            ai              = ai,
+        )
+        self.fighter = fighter
+        self.fighter.entity = self
+
+        if self.ai:
+            self.ai.entity = self
+
+    @property
+    def is_alive(self) -> bool:
+        return self.fighter.hp > 0
```

!!! question "Why the `*` in `Actor.__init__`?"
    The `*` forces all following arguments to be keyword-only. This prevents accidental calls like `Actor("@", (255,255,255), ...)`, which would be hard to read and easy to get wrong.

We wire both back-references the same way: `self.fighter.entity = self` and `self.ai.entity = self` (when present). Every component reaches its owner via `self.entity`, the convention `BaseComponent` declared.

!!! question "Does `deepcopy` handle those back-references?"
    Yes. `copy.deepcopy` keeps a memo of objects it has already copied. When it clones an `Actor`, then sees `fighter.entity` or `ai.entity` pointing back to that same actor, it links the copied component back to the copied actor, not to the original template. That is what lets our entity factories stay as reusable prototypes.

---

## Updating `entities/factories.py`

`player`, `orc`, and `troll` become `Actor` instances with a `Fighter` component. Update `game/entities/factories.py`:

```diff
 from __future__ import annotations

 from game.data import colors, sprites
 from game.entities.components.ai import HostileEnemy
+from game.entities.components.fighter import Fighter
-from game.entities.entity import Entity
+from game.entities.entity import Actor

-player = Entity(
+player = Actor(
     char            = sprites.PLAYER,
     color           = colors.PLAYER,
     name            = "Player",
-    blocks_movement = True,
+    ai              = None,  # player is controlled by the keyboard
+    fighter         = Fighter(hp=30.0, defense=2.0, attack=6.0),
 )

-orc = Entity(
+orc = Actor(
     char            = sprites.ORC,
     color           = colors.ORC,
     name            = "Orc",
-    blocks_movement = True,
     ai              = HostileEnemy(),
+    fighter         = Fighter(hp=18.0, defense=1.0, attack=4.0),
 )

-troll = Entity(
+troll = Actor(
     char            = sprites.TROLL,
     color           = colors.TROLL,
     name            = "Troll",
-    blocks_movement = True,
     ai              = HostileEnemy(),
+    fighter         = Fighter(hp=12.0, defense=0.0, attack=3.0),
 )
```

Orcs are harder to kill (more HP, some defense) and hit harder than trolls, yet the troll is the common spawn (80% in Part 5's `place_entities`). That is deliberate, not a mismatch: the troll is the weak enemy you meet all the time. Its real tricks come later: fleeing at low HP in the exercises below, and regeneration in the Part 18 exercises.

These starting numbers are simple on purpose, so we can check that the combat system works. Part 18 controls how often each monster appears with its procedural difficulty tables.

`blocks_movement=True` disappeared from `player`, `orc`, and `troll` because `Actor.__init__` now passes it to `Entity` internally. Anything that can fight blocks movement by default.

!!! tip "If you completed the Part 5 exercises"
    Keep whichever exercise blocks you added, but update them to use the new actor templates. If you kept the chest, first extend the imports:

    ```diff
    -from game.entities.entity import Actor
    +from game.entities.entity import Actor, Entity
    +from game.entities.render_order import RenderOrder
    ```

    Then keep these blocks below `troll`:

    ```python
    # Part-5. Exercise 2: Weighted monster table
    monster_chances = [
        (orc,   25),
        (troll, 75),
    ]

    # Part-5. Exercise 3: Passive blocking entities
    chest = Entity(
        char            = sprites.CHEST,
        color           = colors.CHEST,
        name            = "Chest",
        blocks_movement = True,
        render_order    = RenderOrder.ITEM,
    )
    ```

    `monster_chances` still works because it stores templates, and those templates are now `Actor` objects instead of plain `Entity` objects. The chest stays a plain `Entity`: it blocks movement, has no AI, and uses `RenderOrder.ITEM` because it is a passive object, not an actor or a corpse. The `min_monsters_per_room` exercise lives in `main.py` and `map_generator.py`, so this file does not need to change it.

---

## MeleeAction does real damage

The combat formula belongs in `Fighter`, not in `MeleeAction`. The action resolves *who* is fighting; the component resolves *how much damage and what happens*. This also helps if you add other kinds of attack later, such as the bow's `ranged_attack` in [Part 27](part-27.md): every damage path goes through `Fighter` without touching the action layer.

Add a TYPE_CHECKING import for `Actor` to `game/entities/components/fighter.py` and add the `melee_attack` method:

```diff
 from __future__ import annotations
+
+from typing import TYPE_CHECKING

 from game.data import colors, sprites
 from game.entities.components.base_component import BaseComponent
 from game.entities.render_order import RenderOrder
+
+if TYPE_CHECKING:
+    from game.entities.entity import Actor
```

`melee_attack` uses the formula `attack² / (attack + defense)`, where defense reduces damage as a ratio of the attacker's own power. ([Background](#choosing-a-damage-formula) explains why we do not use the simpler `attack - defense`.)

```python
    def melee_attack(self, target: Actor) -> None:
        damage = (self.attack * self.attack) / (self.attack + target.fighter.defense)
        attack_msg = f"{self.entity.name.capitalize()} attacks {target.name}"

        print(f"{attack_msg} for {damage:.1f} hit points.")
        target.fighter.hp -= damage
```

`self.entity` is the attacker (`BaseComponent` always knows its owner). `die()` still triggers automatically through the `hp` setter when HP reaches zero.

This formula never reaches exactly `0` as long as `attack > 0`, so `melee_attack` needs no `damage > 0` branch: there is no "no damage" case to report, only larger or smaller hits.

`MeleeAction` now only resolves who is fighting and delegates. It needs the `Actor` class to check that both sides can fight, so import it at the top of `game/actions.py`:

```diff
 from abc import ABC, abstractmethod
 from typing import TYPE_CHECKING

+from game.entities.entity import Actor
+
 if TYPE_CHECKING:
     from game.engine import Engine
-    from game.entity import Entity
+    from game.entities.entity import Entity
```

Then rewrite `MeleeAction`:

```python
class MeleeAction(ActionWithDirection):

    def perform(self, engine: Engine, entity: Entity) -> None:
        dest_x = entity.x + self.dx
        dest_y = entity.y + self.dy
        target = engine.game_map.get_blocking_entity_at(dest_x, dest_y)

        if not target:
            return

        if not isinstance(entity, Actor) or not isinstance(target, Actor):
            return  # Both attacker and defender must be Actors to fight

        entity.fighter.melee_attack(target)
```

We check `isinstance` for **both** sides. In practice today only `Actor` instances can fight, so bumping into a blocking-but-not-fighting entity (a chest, a door) does nothing instead of crashing. If you kept the Part 5 chest exercise, this changes its behavior: the chest still blocks movement, but it no longer triggers a melee attack because it is not combat-capable. Later, those entities can get their own interaction action.

!!! tip "Run it now"
    This is a good moment to run the game. Combat already works: bumping into an enemy deals real damage (watch the messages in the terminal), enemies that reach you hit back, and an enemy reduced to 0 HP turns into a red `%`. If you die, though, your corpse can still walk around; the end of this part fixes that.

---

## GameMap: the actors property

Enemy turns still loop over every entity on the map, but only living actors can act, and the AI is about to expect an `Actor`. So `GameMap` needs a way to list them. Add an `actors` property that yields every living `Actor`.

Update `game/map/game_map.py`:

```diff
-from collections.abc import Iterable
+from collections.abc import Iterable, Iterator
 from typing import TYPE_CHECKING
 ...
+from game.entities.entity import Actor
 from game.map import tile_types

 if TYPE_CHECKING:
-    from game.entity import Entity
+    from game.entities.entity import Entity


 class GameMap:
     ...

+    @property
+    def actors(self) -> Iterator[Actor]:
+        yield from (
+            entity for entity in self.entities
+            if isinstance(entity, Actor) and entity.is_alive
+        )
```

`actors` filters `self.entities` down to the `Actor` instances that are still alive (`is_alive` comes from the `Actor` class). The engine uses it right away for enemy turns, and later parts use it whenever they need the living actors on the map.

Wire it into `Engine` now, so `handle_enemy_turns` gives each AI an `Actor` (the type the AI expects from the next section) instead of any entity from the raw `entities` list:

```diff
-from game.entities.entity import Entity
+from game.entities.entity import Actor
 from game.input_handlers import EventHandler
 from game.map.game_map import GameMap


 class Engine:

     def __init__(
         self,
         game_map: GameMap,
-        player: Entity,
+        player: Actor,
     ) -> None:
         ...

     def handle_enemy_turns(self) -> None:
-        for entity in list(self.game_map.entities):
-            if entity.ai:
-                entity.ai.perform(self, entity)
+        for actor in list(self.game_map.actors):
+            if actor.ai:
+                actor.ai.perform(self, actor)
+
+            if not self.player.is_alive:
+                break
```

The loop stops as soon as the player dies. The player's corpse does not block movement, so without the `break` the next enemy could step onto it and hide it.

If you completed the variable torch radius or fading memory exercises in Part 4, keep the `fov_radius`, `fading_memory`, and `memory_duration` parameters and their assignments in `Engine.__init__()`. This diff only changes the player type and the enemy turn loop.

---

## BaseAI works with actors

Only actors carry AI: `Actor.__init__` is the one place that wires `ai.entity`, and from now on the engine passes an `Actor` to every `perform` call. So the AI can promise the same type. Update the type hints in `game/entities/components/ai.py`:

```diff
 if TYPE_CHECKING:
     from game.engine import Engine
-    from game.entities.entity import Entity
+    from game.entities.entity import Actor


 class BaseAI(BaseComponent):

-    def perform(self, engine: Engine, entity: Entity) -> None:
+    def perform(self, engine: Engine, entity: Actor) -> None:
         raise NotImplementedError()

     def get_path_to(
         self,
         engine: Engine,
-        entity: Entity,
+        entity: Actor,
         dest_x: int,
         dest_y: int,
     ) -> list[tuple[int, int]]:
         ...


 class HostileEnemy(BaseAI):
     """Chases the player when visible; waits otherwise."""

-    def perform(self, engine: Engine, entity: Entity) -> None:
+    def perform(self, engine: Engine, entity: Actor) -> None:
```

!!! note "If you did Part 6 Exercise 1"
    Your `HostileEnemy` has a different docstring and an `__init__` before `perform`. Only the `perform` signature changes: `Entity` becomes `Actor`.

Nothing changes at run time. The gain is for the type checker: AI code can now read `entity.fighter` without an `isinstance` check, because every `Actor` has a `Fighter`. Exercise 3 below uses exactly that, to decide when a monster should flee.

The pathfinding from Part 6 does not need to change. Corpses stop blocking movement when they die, so the `blocks_movement` check in `get_path_to` already ignores them: enemies walk over the remains of their friends.

---

## GameMap: actor lookup and sorted rendering

Two more changes to `GameMap`. First, a small location lookup that later targeting code will use. Second, rendering should draw entities with a higher `render_order` last, so they appear on top.

Update `game/map/game_map.py`:

```diff
+    def get_actor_at(self, x: int, y: int) -> Actor | None:
+        for actor in self.actors:
+            if actor.x == x and actor.y == y:
+                return actor
+
+        return None

     def render(self, console: Console) -> None:
         console.rgb[0 : self.width, 0 : self.height] = np.select(
             condlist   = [self.visible, self.explored],
             choicelist = [self.tiles["in_fov"], self.tiles["out_of_fov"]],
             default    = tile_types.UNSEEN,
         )

-        for entity in self.entities:
-            if self.visible[entity.x, entity.y]:
+        for entity in sorted(self.entities, key=lambda e: e.render_order.value):
+            stays_visible = entity.stays_visible and self.explored[entity.x, entity.y]
+            if self.visible[entity.x, entity.y] or stays_visible:
                 console.print(entity.x, entity.y, entity.char, fg=entity.color)
```

`sorted()` calls the `key` function once per entity and sorts by the number it returns; here the `lambda` returns `render_order.value`. Sorting by `render_order.value` ensures corpses (`CORPSE=1`) render before items (`ITEM=2`), items render before living actors (`ACTOR=3`), and uncategorized entities (`UNKNOWN=4`) render on top of all. If an orc dies on the same tile as another orc, the living orc appears on top; if an entity accidentally keeps the default `UNKNOWN`, it remains visible so the mistake is easy to spot.

!!! info "When a linear scan stops being enough"
    `get_actor_at` and the `actors` property both scan every entity on the floor. A linear scan is fine at this scale (dozens of entities).

    If your game grows to hundreds of entities per floor, the usual fix is a dict keyed by position, or a spatial grid, updated on every move.

!!! note "Part 4 Exercise 3 (`stays_visible`)"
    The render loop now includes `stays_visible` handling in the main path. The `stays_visible` field has been part of `Entity` since Part 5, so this compiles for everyone; if you never set `stays_visible=True` on an entity, the flag stays `False` and the extra check simply has no effect.

    If you did the exercise, your `if` spans three lines; replace all three with the two `+` lines above.

---

## Player death

When the player's HP hits zero, `Fighter.die()` already runs: the player turns into a red `%` and the message `"You died!"` is printed. What we still need is to **stop accepting movement input** so the player cannot keep walking around as a corpse.

!!! note "A very short-lived haunting"
    Without this fix, dying does not actually stop you: `blocks_movement=False` lets your corpse walk anywhere, and nothing in `MeleeAction` checks `is_alive`, so a dead player can still attack.

    If your corpse kills the enemy that killed you, that enemy's corpse also stops blocking. Both corpses share `RenderOrder.CORPSE`, so they can end up on the same tile with only one `%` drawn. For one confusing turn, it looks like you are dragging the body of your killer around the dungeon.

Update `game/input_handlers.py`. `EventHandler` stays exactly as it is; we only add a `GameOverEventHandler` subclass below it that ignores every key except `Escape`:

```python
class GameOverEventHandler(EventHandler):
    """Handles input after the player has died."""

    def event_keydown(self, event: tcod.event.KeyDown) -> Action | None:
        if event.sym == keys.KEY_QUIT_GAME:
            return EscapeAction()

        return None  # All other keys are ignored
```

Now update `Engine` to swap the event handler at the end of each turn if the player is no longer alive:

```diff
-from game.input_handlers import EventHandler
+from game.input_handlers import EventHandler, GameOverEventHandler

 class Engine:
     ...

     def take_turn(self, action: Action) -> None:
         action.perform(self, self.player)
         self.handle_enemy_turns()
         self.update_fov()  # recompute after every action
+
+        if not self.player.is_alive:
+            self.event_handler = GameOverEventHandler()
```

We check `is_alive` **after** `handle_enemy_turns`, so a player killed by an enemy on its turn is detected before the next event is processed. After this point, only `Escape` is accepted. The player is stuck looking at their remains.

---

## Testing your work

Run the game with `uv run main.py` (or `python main.py`):

- [ ] Walking into an orc prints: `"Player attacks Orc for 5.1 hit points."`
- [ ] Orcs attack back when adjacent: `"Orc attacks Player for 2.7 hit points."`
- [ ] When an enemy's HP reaches zero, it prints `"The Orc is dead!"` and its tile changes to a red `%`
- [ ] Dead enemies no longer block movement: you can walk through corpses
- [ ] When the player's HP reaches zero, `"You died!"` appears, the `@` becomes a red `%`, and movement stops
- [ ] Corpses (`%`) render under living actors when on the same tile
- [ ] If you kept the chest exercise, walking into a chest blocks movement but does not print a combat message

!!! info "Player HP is not displayed yet"
    There is no health bar. You can track player HP by adding `print(f"HP: {self.player.fighter.hp}")` temporarily in `Engine.take_turn`, after the enemy turns. Part 8 adds the full UI.

![Screenshot 1](images/part_7_screenshot_1.png)

---

## Summary

Combat is now fully functional. Key additions:

- **Fighter component**: owns HP, defense, attack, and triggers death at 0 HP
- **Actor**: an `Entity` subclass that always has a Fighter and optionally AI
- **Damage formula**: `attack² / (attack + defense)`, scales with the attacker so defense never blocks a hit outright
- **RenderOrder**: enum that controls draw order on shared tiles
- **GameOverEventHandler**: locks input after player death

**Current architecture**:

- `Actor`: specialized entity for anything alive and combat-capable
- `Fighter`: component that owns combat stats and death behavior
- `BaseComponent`: shared base for components with an entity back-reference
- `BaseAI` / `HostileEnemy`: enemy behavior, now an actor component
- `RenderOrder`: controls entity draw order
- `GameOverEventHandler`: replaces normal input after player death

**Class Diagram**:

![classes](images/classes/part7_classes.png)

**File structure**:

```text
main.py                               ← modified
game/
├── __init__.py
├── actions.py                  ← modified
├── engine.py                   ← modified
├── input_handlers.py           ← modified
├── data/
│   ├── __init__.py
│   ├── colors.py               ← modified
│   ├── keys.py
│   └── sprites.py              ← modified
├── entities/
│   ├── __init__.py             ← new
│   ├── entity.py               ← moved (game/entity.py), modified
│   ├── factories.py            ← moved (game/entity_factories.py), modified
│   ├── render_order.py         ← new
│   └── components/
│       ├── __init__.py         ← moved (game/components/__init__.py)
│       ├── ai.py               ← moved (game/components/ai.py), modified
│       ├── base_component.py   ← new
│       └── fighter.py          ← new
└── map/
    ├── __init__.py
    ├── game_map.py             ← modified
    ├── tile_types.py
    └── map_generator.py        ← modified
```

---

## Exercises

The next parts assume you did these exercises. Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in, and when a later part builds on an exercise, it points out the code that comes from it.

1. **Feedback for non-combat blockers**:

    If you kept the chest exercise from Part 5, bumping into the chest now blocks movement but prints nothing, because the chest is an `Entity`, not an `Actor`. Update `MeleeAction.perform()` so that when the player bumps into a blocking non-actor, it prints something like `"The Chest blocks your way."` instead of silently doing nothing.

    ??? note "Reference implementation"
        In `MeleeAction.perform()` (`game/actions.py`), split the combined `isinstance` check in two, so a blocking non-actor gets its own branch:

        ```diff
                 if not target:
                     return

        -        if not isinstance(entity, Actor) or not isinstance(target, Actor):
        -            return  # Both attacker and defender must be Actors to fight
        +        # Part-7. Exercise 1: Feedback for non-combat blockers
        +        if not isinstance(target, Actor):
        +            if entity is engine.player:
        +                print(f"The {target.name} blocks your way.")
        +            return
        +
        +        # Both attacker and defender must be Actors to fight
        +        if not isinstance(entity, Actor):
        +            return

                 entity.fighter.melee_attack(target)
        ```

        The `entity is engine.player` check keeps the message for the player only. An enemy that bumps into a chest while chasing you should not print anything.

2. **Combat effect: critical hits**:

    [Appendix 2](append-2.md) discusses combat effects in more detail. Add the simplest version of one of those effects now: a critical hit.

    Add `critical_chance: float = 0.1` and `critical_multiplier: float = 2.0` parameters to `Fighter.__init__()`, store them on the component, and update `melee_attack()` so it calculates `base_damage` first:

    ```python
    base_damage = (self.attack * self.attack) / (self.attack + target.fighter.defense)

    if dice.rng.random() < self.critical_chance:
        damage = base_damage * self.critical_multiplier

    else:
        damage = base_damage
    ```

    You will want a small `critical_hit` bool alongside `damage`: once the calculation is done, the number alone no longer tells you whether it was a crit. Print `"critical hit!"` whenever the crit triggers. `base_damage` is never `0` with this formula, so unlike a subtraction-based formula there is no absorbed-crit edge case to special-case.

    The roll does not use Python's shared `random` module. It uses a generator of our own, so a run stays reproducible from its seed. Create `game/dice.py` with one module-level generator, `rng = random.Random()`, import it with `from game import dice`, and seed it in `main.py` right after the seed is printed: `dice.rng.seed(f"{seed}:dice")`. Later parts use the same `dice.rng` for every random event during play.

    With only the default values, every creature has the same chance and multiplier. If you want more variety, pass your own values to some templates in `factories.py`, for example a troll that rarely lands a critical hit and an orc whose critical hits hurt more.

    ??? note "Reference implementation"
        Create `game/dice.py`:

        ```python
        from __future__ import annotations

        import random

        rng = random.Random()
        ```

        Seed it in `main.py`:

        ```diff
         import tcod

        +from game import dice
         from game.engine import Engine
        ```

        ```diff
             print(f"Game seed: {seed}")
        +    dice.rng.seed(f"{seed}:dice")  # Part-7. Exercise 2: Combat effect: critical hits
        ```

        `game/dice.py` holds one generator for everything random that happens during play. The map generator keeps its own `random.Random(seed)` from Part 4. If both used the same generator, one extra critical hit would change every floor generated after it, and the same seed would no longer build the same dungeon.

        `random.seed()` also accepts a string, and it always turns the same string into the same number. `f"{seed}:dice"` gives the dice their own seed, taken from the game seed. Seeding them with `seed` itself would make them repeat the map generator's numbers. So the seed printed at startup is still the only number you need: with it, and the same keys, a run plays again exactly. This also needs the entity list from Part 2: the monsters always act in the same order, so they use the dice in the same order.

        In `game/entities/components/fighter.py`, import the dice:

        ```diff
         from typing import TYPE_CHECKING

        +from game import dice
         from game.data import colors, sprites
        ```

        Extend `Fighter.__init__()`:

        ```python
            def __init__(
                self,
                hp: float,
                defense: float,
                attack: float,
                # Part-7. Exercise 2: Combat effect: critical hits
                critical_chance: float     = 0.1,
                critical_multiplier: float = 2.0,
            ) -> None:
                self.max_hp              = float(hp)
                self._hp: float          = float(hp)
                self.defense             = float(defense)
                self.attack              = float(attack)
                self.critical_chance     = float(critical_chance)
                self.critical_multiplier = float(critical_multiplier)
        ```

        Then update `melee_attack()`:

        ```python
            def melee_attack(self, target: Actor) -> None:
                base_damage = (self.attack * self.attack) / (self.attack + target.fighter.defense)

                # Part-7. Exercise 2: Combat effect: critical hits
                if dice.rng.random() < self.critical_chance:
                    damage = base_damage * self.critical_multiplier
                    critical_hit = True
                else:
                    damage = base_damage
                    critical_hit = False

                attack_msg = f"{self.entity.name.capitalize()} attacks {target.name}"

                if critical_hit:
                    print("critical hit!")

                print(f"{attack_msg} for {damage:.1f} hit points.")
                target.fighter.hp -= damage
        ```

        The new parameters have default values, so the existing templates in `factories.py` keep working without changes.

3. **Flee behavior**:

    Add a `CowardEnemy` AI class that moves *away* from the player. Then make fleeing a per-creature property rather than hardcoded logic:

    - Add a `flee_threshold: float = 0.0` parameter to `Fighter.__init__`. A value of `0.0` means the creature never flees; `0.25` means it flees when HP drops below 25% of max.
    - Add a `should_flee() -> bool` method to `Fighter` that returns `True` when `hp / max_hp` is below `flee_threshold`.
    - In `HostileEnemy.perform()`, after the FOV check (the enemy can only decide to flee if it can see the player), call `entity.fighter.should_flee()`. If you did Part 6 Exercise 1, that is the start of the in-sight branch, right after the monster updates `target_position`. If it returns `True`, create a `CowardEnemy`, assign it as the entity's AI, print a flee message, and let it act immediately this turn.
    - In factories, give the troll `flee_threshold=0.6`. Orcs are brave and never flee (default `flee_threshold=0.0`). The troll's early retreat will pay off later when you add regeneration.

    Observe how orcs and trolls behave differently at low HP.

    ??? note "Reference implementation"
        In `game/entities/components/fighter.py`, add the parameter and the method. The listing assumes you did Exercise 2; if you did not, ignore the critical-hit lines:

        ```diff
                 critical_multiplier: float = 2.0,
        +        # Part-7. Exercise 3: Flee behavior
        +        flee_threshold: float      = 0.0,
             ) -> None:
                 ...
                 self.critical_multiplier = float(critical_multiplier)
        +        self.flee_threshold      = float(flee_threshold)
        ```

        ```python
            # Part-7. Exercise 3: Flee behavior
            def should_flee(self) -> bool:
                return self.flee_threshold > 0.0 and self.hp / self.max_hp < self.flee_threshold
        ```

        In `game/entities/components/ai.py`, switch to `CowardEnemy` right after the FOV check:

        ```diff
                 if not engine.game_map.visible[entity.x, entity.y]:
                     return  # Enemy is not in player's FOV; it cannot see the player either

        +        # Part-7. Exercise 3: Flee behavior
        +        if entity.fighter.should_flee():
        +            entity.ai = CowardEnemy()
        +            entity.ai.entity = entity
        +            print(f"The {entity.name} flees!")
        +            entity.ai.perform(engine, entity)
        +            return
        +
                 target = engine.player
        ```

        If you did Part 6 Exercise 1, the check goes at the start of the in-sight branch instead:

        ```diff
                 if engine.game_map.visible[entity.x, entity.y]:
                     # In sight: remember where the player is, then engage
                     self.target_position = (target.x, target.y)

        +            # Part-7. Exercise 3: Flee behavior
        +            if entity.fighter.should_flee():
        +                entity.ai = CowardEnemy()
        +                entity.ai.entity = entity
        +                print(f"The {entity.name} flees!")
        +                entity.ai.perform(engine, entity)
        +                return
        +
                     dx = target.x - entity.x
        ```

        The new AI is a component like any other, so it needs its `entity` back-reference before it acts.

        At the end of the same file, add the new AI. It looks at the eight neighbor tiles and steps to the free one that is farthest from the player. If no tile increases the distance, the troll stays where it is:

        ```python
        # Part-7. Exercise 3: Flee behavior
        class CowardEnemy(BaseAI):

            def perform(self, engine: Engine, entity: Actor) -> None:
                if not engine.game_map.visible[entity.x, entity.y]:
                    return  # Out of player FOV; cannot act.

                target = engine.player
                current_distance = max(abs(target.x - entity.x), abs(target.y - entity.y))
                best_move: tuple[int, int] | None = None
                best_distance = current_distance

                for dx in (-1, 0, 1):
                    for dy in (-1, 0, 1):
                        if dx == 0 and dy == 0:
                            continue

                        dest_x = entity.x + dx
                        dest_y = entity.y + dy

                        if not engine.game_map.in_bounds(dest_x, dest_y):
                            continue

                        if not engine.game_map.tiles["walkable"][dest_x, dest_y]:
                            continue

                        if engine.game_map.get_blocking_entity_at(dest_x, dest_y):
                            continue

                        distance = max(abs(target.x - dest_x), abs(target.y - dest_y))
                        if distance > best_distance:
                            best_move = (dx, dy)
                            best_distance = distance

                if best_move:
                    MovementAction(*best_move).perform(engine, entity)
        ```

        `CowardEnemy` uses `MovementAction`, not `BumpAction`, so a fleeing troll never attacks, even when you corner it.

        Finally, in `game/entities/factories.py`:

        ```diff
         troll = Actor(
             char            = sprites.TROLL,
             color           = colors.TROLL,
             name            = "Troll",
             ai              = HostileEnemy(),
        -    fighter         = Fighter(hp=12.0, defense=0.0, attack=3.0),
        +    # Part-7. Exercise 3: Flee behavior
        +    fighter         = Fighter(hp=12.0, defense=0.0, attack=3.0, flee_threshold=0.6),
         )
        ```
