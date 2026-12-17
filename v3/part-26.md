# Part 26: Hits You Can See

In **Part 25** the lightning bolt learned to fly, but its hit leaves no mark: the line disappears, and only the message log says that something happened. The fireball and the confusion scroll still work at once. This part shows the hits.

**Part 27** builds on this part: it adds ranged combat, and its arrows flash on their target in the same way.

---

## What You Will Build

By the end of Part 26, the lightning bolt flashes on its target before it does damage, and the fireball scroll sends a bolt of fire to the target tile, where it explodes in a disc of light. The confusion scroll throws a small dot, and its target flashes before it starts to stumble. Every melee hit flashes too: white when you attack, red when a monster attacks. As in Part 25, the scrolls apply their damage and their messages after the animations; a melee hit applies its damage at once, and the flash only shows it.

## Learning goals

In this part we will:

- Build two animations that color the background of the tiles: a flash on one tile, and an explosion on many
- Chain animations: a callback that starts the next animation instead of applying the effect
- Animate the fireball, and move its "no targets" check before the scroll is used
- Animate the confusion scroll with the pieces we already have
- Flash every melee hit, with its own color when the player is the one hit

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [Constants, sprites, and colors](#constants-sprites-and-colors). You can come back here at any time, even after you finish the tutorial, when you know the game from the inside and some of these ideas will mean more.

### When something is hit, show it

This is a rule worth keeping in any game: when something is hit, show it. A hit that the player cannot see feels like nothing happened. At the end of Part 25, the lightning bolt breaks this rule: the line reaches the orc, the line disappears, and the orc's tile looks exactly as before.

We show a hit in two ways:

- A **flash**: the background of one tile takes a color, and the color fades away. The lightning bolt, the confusion scroll, and every melee hit use it on their target.
- An **explosion**: the same on many tiles at once, stronger where the blast is stronger. The fireball uses it.

Both change the background of the tile, not its glyph, so the monster stays visible under the color.

### Animations that start other animations

A hit comes after the flight: the flash can only start when the bolt arrives. So the callback of the bolt does not apply the effect any more. It adds the next animation, and the callback of that animation applies the effect:

```text
lightning:  bolt     ──► flash      ──► strike()
fireball:   fireball ──► explosion  ──► burn()
confusion:  dot      ──► flash      ──► confuse()
```

The rule from Part 25 does not change: **check now, apply on arrival**. Every check happens before the first animation starts; only the effect waits for the last one.

---

## Constants, sprites, and colors

Add the duration of a flash to the animation constants in `game/data/config.py`:

```diff
 PROJECTILE_MAX_DURATION  = 0.33    # seconds
+FLASH_DURATION           = 0.15    # seconds
 ANIMATION_STAGGER        = 0.05    # seconds between the starts of two animations
```

The fireball has its own glyph, a `*`, and so does the confusion scroll, a `.`. Add them to `game/data/sprites.py`, before the direction glyphs:

```diff
+# Projectile sprites
+FIREBALL  = "*"
+CONFUSION = "."
+
 # Projectile sprites, by direction of travel
 PROJECTILE_HORIZONTAL = "-"
```

In `game/data/colors.py`, the animation colors grow from one to eight. Replace the block:

```python
# Animation colors
LIGHTNING_BOLT       = Color(255, 255,   0)
LIGHTNING_FLASH      = Color(255, 255, 160)
FIREBALL_PROJECTILE  = Color(255, 160,   0)
FIREBALL_EXPLOSION   = Color(255,  96,   0)
CONFUSION_PROJECTILE = Color(207,  63, 255)
CONFUSION_FLASH      = Color(223, 127, 255)
PLAYER_ATTACK_FLASH  = Color(224, 224, 224)
ENEMY_ATTACK_FLASH   = Color(255,  64,  64)
```

---

## Flash and explosion

A flash colors the background of one tile, and the color fades away. An explosion does the same on many tiles at once. Both use numpy, so import it at the top of `game/animations.py`:

```diff
 from typing import TYPE_CHECKING, ClassVar

+import numpy as np
 import tcod.los
```

Then add both classes after `Projectile`, before `Animations`:

```python
class Flash(Animation):
    """A color on the background of one tile that fades away."""

    def __init__(
        self,
        x: int,
        y: int,
        color: Color,
        on_finish: Callable[[], None] | None = None,
    ) -> None:
        super().__init__(duration=config.FLASH_DURATION, on_finish=on_finish)
        self.x     = x
        self.y     = y
        self.color = color

    def is_visible(self, game_map: GameMap) -> bool:
        return bool(game_map.visible[self.x, self.y])

    def render(self, console: Console, game_map: GameMap) -> None:
        if not game_map.visible[self.x, self.y]:
            return

        alpha = 1.0 - self.progress
        background = console.rgb["bg"][self.x, self.y]
        background[:] = background * (1.0 - alpha) + np.asarray(self.color) * alpha


class Explosion(Animation):
    """A flash on many tiles at once, stronger where the weight is higher."""

    def __init__(
        self,
        weights: np.ndarray,
        color: Color,
        on_finish: Callable[[], None] | None = None,
    ) -> None:
        super().__init__(duration=config.FLASH_DURATION, on_finish=on_finish)
        self.weights = weights
        self.color   = color

    def is_visible(self, game_map: GameMap) -> bool:
        return bool(np.any((self.weights > 0.0) & game_map.visible))

    def render(self, console: Console, game_map: GameMap) -> None:
        width, height = self.weights.shape
        alpha = self.weights * game_map.visible * (1.0 - self.progress)
        alpha = alpha[..., np.newaxis]
        background = console.rgb["bg"][0:width, 0:height]
        background[:] = background * (1.0 - alpha) + np.asarray(self.color) * alpha
```

Both `render()` methods use the same formula: they mix the tile's own background with the animation color. `alpha` is the share of the animation color: `1.0` when the flash starts, `0.0` when it ends. So the tile starts with the full color and slowly gets its own color back.

`console.rgb["bg"][self.x, self.y]` is a numpy **view**: it does not copy the three color values, it points at them inside the console. Writing into it with `[:]` changes the console itself, the same in-place assignment that `update_fov()` has used since Part 4.

The explosion takes its weights from `get_aoe_weights_in_radius` (Part 12), the same array that the fireball uses for its damage. So the explosion has the same shape as the damage: strong in the center, weaker at the edge, and nothing behind a wall that stops the blast. So in `render()`, `alpha` starts at the weight of each tile, not at `1.0` like the flash: full color where the fireball does full damage, less where it does less. Multiplying by `game_map.visible` removes the tiles the player cannot see; without it, the flash would show the shape of rooms the player has not explored yet.

!!! tip "Broadcasting: `[..., np.newaxis]`"
    `alpha` has one value per tile, so its shape is `(width, height)`. The background has three values per tile (red, green, blue), so its shape is `(width, height, 3)`. Numpy cannot multiply those two shapes directly.

    `alpha[..., np.newaxis]` adds a last axis of size 1, so the shape becomes `(width, height, 1)`. `...` (the `Ellipsis` object) means "all the axes that are already there". Now numpy can **broadcast**: when one array has size 1 on an axis, numpy repeats its values along that axis. Each tile's alpha is used three times, once per color channel.

    `np.asarray(self.color)` has the shape `(3,)`, and broadcasts the other way: the same three color values are used for every tile.

---

## Lightning: a flash before the damage

In `game/entities/components/consumable.py`, import the new animations and the sprites:

```diff
-from game.animations import Animations, Projectile
-from game.data import colors
+from game.animations import Animations, Explosion, Flash, Projectile
+from game.data import colors, sprites
```

The fireball section below uses `Explosion` and `sprites`; until then your editor may mark them as unused.

In `LightningDamageConsumable`, the bolt no longer calls `strike()` when it arrives. It calls a new method, `flash()`, which adds the flash, and the flash calls `strike()` when it ends:

```diff
                 trail     = True,
-                on_finish = lambda: self.strike(target, consumer),
+                on_finish = lambda: self.flash(engine, target, consumer),
             ),
             engine.game_map,
         )

+    def flash(self, engine: Engine, target: Actor, consumer: Actor) -> None:
+        Animations.add(
+            Flash(
+                x         = target.x,
+                y         = target.y,
+                color     = colors.LIGHTNING_FLASH,
+                on_finish = lambda: self.strike(target, consumer),
+            ),
+            engine.game_map,
+        )
+
     def strike(self, target: Actor, consumer: Actor) -> None:
```

`flash()` runs inside `Animations.update()`, and it adds a new animation to the list. The `while` loop of `update()` sees it at once (Part 25), so the flash starts the moment the bolt arrives.

`strike()` does not change. Its `is_alive` guard still matters: the target was alive when the bolt left, and the flash only makes the wait longer.

!!! tip "Run it now"
    If you run the game now, read a lightning scroll with an orc in sight. The yellow line grows from you to the orc, as in Part 25, but now the orc's tile flashes pale yellow for a moment, and only then does the message log show the strike and the damage. Read a second scroll if you have one, and watch the order again: bolt, flash, message, enemy turn.

---

## Fireball: a projectile, then an explosion

The fireball uses two animations in a row. The projectile flies to the target tile; when it arrives, its callback adds the explosion; when the explosion ends, its callback applies the damage.

First, the checks. Today the fireball finds out that it hit nobody only at the end, after the loop that deals the damage. With the rule "check now, apply on arrival", that check must happen first. Replace the end of `FireballDamageConsumable.activate()`, after the visibility check:

```diff
         x, y = target_pos
-        target_area = engine.game_map.get_aoe_weights_in_radius(x, y, self.radius)
-        targets_hit = False
-        for actor in list(engine.game_map.actors):
-            weight = float(target_area[actor.x, actor.y])
-            if weight > 0.0:
-                damage = self.damage * weight
-                MessageLog.add_message(
-                    f"The {actor.name} is engulfed in a fiery explosion,"
-                    f" taking {damage:.1f} damage!",
-                    colors.PLAYER_ATTACK,
-                )
-                actor.fighter.take_damage(damage, attacker=consumer)
-                targets_hit = True
-
-        if not targets_hit:
-            raise Impossible("There are no targets in the radius.")
-
-        self.consume()
+        weights = engine.game_map.get_aoe_weights_in_radius(x, y, self.radius)
+        if not any(weights[actor.x, actor.y] > 0.0 for actor in engine.game_map.actors):
+            raise Impossible("There are no targets in the radius.")
+
+        self.consume()
+        Animations.add(
+            Projectile(
+                start     = (consumer.x, consumer.y),
+                end       = (x, y),
+                color     = colors.FIREBALL_PROJECTILE,
+                char      = sprites.FIREBALL,
+                on_finish = lambda: self.explode(engine, target_pos, consumer),
+            ),
+            engine.game_map,
+        )
```

This is the first projectile with its own `char`: it always draws `*`, whatever the direction of each step.

The two steps that run later need `np.ndarray` for a type annotation, and only for that, so import numpy in the `TYPE_CHECKING` block at the top of the file:

```diff
 if TYPE_CHECKING:
+    import numpy as np
+
     from game.actions import Action
```

Then add the two steps after `activate()`:

```python
    def explode(self, engine: Engine, center: tuple[int, int], consumer: Actor) -> None:
        weights = engine.game_map.get_aoe_weights_in_radius(*center, self.radius)
        Animations.add(
            Explosion(
                weights   = weights,
                color     = colors.FIREBALL_EXPLOSION,
                on_finish = lambda: self.burn(engine, weights, consumer),
            ),
            engine.game_map,
        )

    def burn(self, engine: Engine, weights: np.ndarray, consumer: Actor) -> None:
        for actor in list(engine.game_map.actors):
            weight = float(weights[actor.x, actor.y])
            if weight > 0.0:
                damage = self.damage * weight
                MessageLog.add_message(
                    f"The {actor.name} is engulfed in a fiery explosion,"
                    f" taking {damage:.1f} damage!",
                    colors.PLAYER_ATTACK,
                )
                actor.fighter.take_damage(damage, attacker=consumer)
```

`burn()` is the old damage loop, unchanged, including the `list()` copy from Part 19 that lets a dying monster drop its loot. It needs no `is_alive` guard of its own: `game_map.actors` only lists living actors, and it reads the map when the explosion ends, not when the scroll was read.

Like `flash()` for the lightning, `explode()` adds its animation from inside a callback, and the `while` loop of `update()` starts the explosion at once.

`explode()` computes the weights again, from the center, instead of receiving them from `activate()`. The result is the same, because nothing changes the map while the fireball flies. But it keeps each step simple: `activate()` uses the weights to check, and `explode()` uses them to act, with the map as it is when the fireball arrives.

!!! tip "Run it now"
    If you run the game now, read a fireball scroll and select a group of monsters. An orange `*` flies from you to the target, the area flashes orange, strongest in the center, and then the damage messages appear. Select an area with no actor in the highlight, not even you: the game says there are no targets, and you keep the scroll.

    For a harder test, stand next to the target tile. Your own fireball hurts you, as it always did since Part 12. If it kills you, "You died!" appears only after the explosion ends.

---

## Confusion: a dot, then a flash

The confusion scroll still works at once. Giving it an animation needs no new idea: it throws a purple `.` at its target, the target's tile flashes, and only then does the enemy start to stumble. It is the lightning bolt with another glyph and no trail.

In `ConfusionConsumable`, the checks at the start of `activate()` stay. The effect at the end moves into two new methods:

```diff
         if target is consumer:
             raise Impossible("You cannot confuse yourself!")

-        MessageLog.add_message(
-            f"The eyes of the {target.name} look vacant, as it starts to stumble around!",
-            colors.STATUS_EFFECT_APPLIED,
-        )
-        if isinstance(target.ai, ConfusedEnemy):
-            target.ai.turns_remaining = self.number_of_turns
-        else:
-            target.ai = ConfusedEnemy(
-                entity          = target,
-                previous_ai     = target.ai,
-                turns_remaining = self.number_of_turns,
-            )
-        self.consume()
+        self.consume()
+        Animations.add(
+            Projectile(
+                start     = (consumer.x, consumer.y),
+                end       = (target.x, target.y),
+                color     = colors.CONFUSION_PROJECTILE,
+                char      = sprites.CONFUSION,
+                on_finish = lambda: self.flash(engine, target),
+            ),
+            engine.game_map,
+        )
+
+    def flash(self, engine: Engine, target: Actor) -> None:
+        Animations.add(
+            Flash(
+                x         = target.x,
+                y         = target.y,
+                color     = colors.CONFUSION_FLASH,
+                on_finish = lambda: self.confuse(target),
+            ),
+            engine.game_map,
+        )
+
+    def confuse(self, target: Actor) -> None:
+        if not target.is_alive:
+            return
+
+        MessageLog.add_message(
+            f"The eyes of the {target.name} look vacant, as it starts to stumble around!",
+            colors.STATUS_EFFECT_APPLIED,
+        )
+        if isinstance(target.ai, ConfusedEnemy):
+            target.ai.turns_remaining = self.number_of_turns
+        else:
+            target.ai = ConfusedEnemy(
+                entity          = target,
+                previous_ai     = target.ai,
+                turns_remaining = self.number_of_turns,
+            )
```

The chain is the same as the lightning bolt's: `activate()` checks, consumes, and adds the projectile; `flash()` adds the flash when the dot arrives; `confuse()` applies the effect when the flash ends. `confuse()` has an `is_alive` guard for the same reason as `strike()`: confusing a corpse would give a dead body a new AI.

!!! tip "Run it now"
    If you run the game now, read a confusion scroll and select an orc. A purple dot flies to it, its tile flashes, and then the log says that its eyes look vacant. On the next turns, the orc stumbles around as before. Select an empty tile or yourself: the game refuses at once, with no animation, and you keep the scroll.

---

## Melee: a flash on every hit

The scrolls now follow the rule "when something is hit, show it", but the most common hit in the game does not: a melee attack still changes only the message log. In `game/actions.py`, import the animations:

```diff
+from game.animations import Animations, Flash
 from game.data import colors, config
```

Then add the flash at the end of `MeleeAction.perform()`:

```diff
         entity.fighter.melee_attack(target)
+
+        if entity is engine.player:
+            color = colors.PLAYER_ATTACK_FLASH
+        else:
+            color = colors.ENEMY_ATTACK_FLASH
+
+        Animations.add(
+            Flash(
+                x     = target.x,
+                y     = target.y,
+                color = color,
+            ),
+            engine.game_map,
+        )
```

This flash has no callback, and the damage does not wait for it. The scrolls wait because something travels to the target; a sword does not travel, so there is nothing to arrive. The game rules stay exactly as they were, and the flash only shows what already happened.

The two colors carry information. A white flash means that you hit something; a red flash means that something hit you. In a fight with three orcs around you, you see at once whether any of them hit you this turn; the message log tells you how many.

!!! tip "Run it now"
    If you run the game now, attack an orc. Its tile flashes white, and on its turn your tile flashes red when it hits back. The message log shows the attacks at the same moment the flashes start.

---

## Testing Part 26

Run the game with `uv run main.py` (or `python main.py`):

- [ ] A lightning scroll draws a line to the nearest visible enemy and flashes on it, and the message and the damage come after the flash
- [ ] A fireball flies to the target as an orange `*`, the area flashes, and the damage messages come after the explosion
- [ ] A confusion scroll throws a purple `.` at its target, the target flashes, and the confusion starts after the flash
- [ ] A melee hit flashes white when you attack and red when a monster attacks; count the hits in the message log
- [ ] A fireball with no target in the radius shows "There are no targets in the radius." and the scroll stays in the inventory
- [ ] With `ANIMATION_DURATION_SCALE = 0.0` in `config.py`, nothing animates, and every spell does the same damage, in the same order, as with animations
- [ ] A fireball that kills you shows "You died!" only after the explosion
- [ ] Close the window while a fireball flies (aim it so you survive), then continue the game: the damage was applied, and the turn is over. A higher `ANIMATION_DURATION_SCALE` gives you more time to close the window

If all of this works, Part 26 is complete.

---

## Summary

The lightning, fireball, and confusion scrolls now show where they hit, and the effect still lands only when the animation ends. Melee hits flash too, in white or red. Key additions:

- **`Flash` and `Explosion`**: they mix an animation color into the background of the console, through a numpy view, with broadcasting for the explosion
- **Chained animations**: a callback that adds the next animation (`flash()`, `explode()`), and a last callback that applies the effect (`strike()`, `burn()`, `confuse()`)
- **Fireball**: the "no targets" check now runs before the scroll is used, and the damage loop moved unchanged into `burn()`
- **Confusion**: a dot and a flash, built only from pieces that already existed
- **Melee**: a flash with no callback, because a melee hit has nothing to wait for; its color tells who was hit

**Local Class Diagram**:

![classes](images/classes/part26_local_classes.png)

**File structure**:

```text
main.py
game/
├── __init__.py
├── actions.py                  ← modified
├── animations.py               ← modified
├── camera.py
├── dice.py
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
│   ├── colors.py               ← modified
│   ├── config.py               ← modified
│   ├── keys.py
│   └── sprites.py              ← modified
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
│       ├── consumable.py       ← modified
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

Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in.

1. **Light beyond the radius**:

    A lightning bolt and an explosion are bright. Make them light up the area around them, further than the damage reaches: every tile that the light reaches becomes explored, so it appears on the map even if the player never saw it.

    This is a game rule, not a decoration, so it belongs in the callbacks, not in `render()`: it must also happen with `ANIMATION_DURATION_SCALE = 0.0`. Compute the lit tiles with `tcod.map.compute_fov` from the center of the light, as `update_fov()` does from the player since Part 4, with a new `SPELL_LIGHT_RADIUS` constant. Then add them to `game_map.explored`. Call it from `flash()` (the lightning, centered on the target) and from `explode()` (the fireball, centered on the explosion). Both already receive the engine.

    ??? note "Reference implementation"
        Add the radius to `game/data/config.py`:

        ```python
        # Part-26. Exercise 1: Light beyond the radius
        SPELL_LIGHT_RADIUS = 6
        ```

        In `game/entities/components/consumable.py`, import the FOV functions and `config`:

        ```diff
         from typing import TYPE_CHECKING

        +import tcod.constants
        +import tcod.map
        +
         from game.actions import (
        ```

        ```diff
        -from game.data import colors, sprites
        +from game.data import colors, config, sprites
        ```

        Add a helper above the `Consumable` class:

        ```python
        # Part-26. Exercise 1: Light beyond the radius
        def light_up(engine: Engine, x: int, y: int) -> None:
            """Mark as explored every tile that a light at (x, y) reaches."""
            game_map = engine.game_map
            lit = tcod.map.compute_fov(
                game_map.tiles["transparent"],
                (x, y),
                radius    = config.SPELL_LIGHT_RADIUS,
                algorithm = tcod.constants.FOV_SHADOW,
            )
            game_map.explored |= lit

            # Part-4. Exercise 4: Fading memory
            if engine.fading_memory:
                game_map.memory[lit] = engine.memory_duration
        ```

        With fading memory (Part 4 Exercise 4), `update_fov()` rebuilds `explored` from `memory` at the end of every turn, so the light must also refresh `memory`, or it would disappear at once. If you skipped that exercise, omit the last three lines.

        In `LightningDamageConsumable.flash()`, light up the target's tile before the flash starts:

        ```diff
             def flash(self, engine: Engine, target: Actor, consumer: Actor) -> None:
        +        light_up(engine, target.x, target.y)  # Part-26. Exercise 1: Light beyond the radius
                 Animations.add(
        ```

        And in `FireballDamageConsumable.explode()`, at the center of the explosion:

        ```diff
             def explode(self, engine: Engine, center: tuple[int, int], consumer: Actor) -> None:
        +        light_up(engine, *center)  # Part-26. Exercise 1: Light beyond the radius
                 weights = engine.game_map.get_aoe_weights_in_radius(*center, self.radius)
        ```

        The light does not depend on the target being alive: even a bolt that hits a corpse still lights the room.
