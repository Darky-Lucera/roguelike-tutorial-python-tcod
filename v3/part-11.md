# Part 11: Targeting

## What You Will Build

By the end of Part 11, the player will be able to read two spell scrolls. A lightning bolt strikes the nearest enemy on its own. A confusion scroll opens a targeting cursor: the player picks an enemy with the keyboard or the mouse, and that enemy stumbles around for a few turns. Part 12 adds the fireball, which hits a whole area.

## Learning goals

In this part we will:

- Add a targeting cursor the player moves with keyboard or mouse
- Implement two spell scrolls: lightning bolt (auto-target) and confusion (cursor)
- Let an item ask for a target without making the game logic depend on the user interface
- Add a `ConfusedEnemy` AI that wanders randomly

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [Add entity.distance()](#add-entitydistance). You can come back here at any time, even after you finish the tutorial, when you know the game from the inside and some of these ideas will mean more.

### Targeting as a game state

So far, every keypress either moves the player or triggers an action. Spells that require targeting need a different mode: the player moves a cursor around the map and confirms a target, or presses Escape to cancel.

This is a job for the game states from Part 10. When the player uses a targeting scroll, we switch to a new game state. That state:

1. Intercepts all keyboard and mouse input
2. Draws the cursor (and, for an area spell, the area that will be hit) on every frame
3. On confirm, runs the action and returns to `MainGameState`
4. On Escape, cancels and returns to `MainGameState`

```text
MainGameState
  │  player presses i → use scroll
  ▼
InventoryUseState
  │  scroll.consumable.get_action() returns a TargetRequest
  │  GameState.use_item() installs the targeting state
  ▼
SingleRangedAttackState
  │  player confirms target → ItemAction(scroll, target)
  ▼
MainGameState  (back to normal play)
```

---

## Add entity.distance()

The spell code needs a reusable way to measure the distance from an entity to a map coordinate. `entity.py` did not need `math` before this chapter, so add the import at the top of the file:

```diff
 import copy
+import math
 from typing import TYPE_CHECKING
```

Then add the method to `Entity`:

```python
    def distance(self, x: int, y: int) -> float:
        return math.hypot(self.x - x, self.y - y)
```

!!! tip "`math.hypot` vs manual sqrt"
    `math.hypot(a, b)` computes `sqrt(a² + b²)` in one call. It is more readable than `math.sqrt(a*a + b*b)`, numerically stable, and about as fast.

    When you only need to *compare* a distance against a threshold, you can skip `sqrt` entirely: `dx*dx + dy*dy <= r*r` is equivalent to `hypot(dx, dy) <= r` but avoids any floating-point root. Part 12 uses that trick in `get_aoe_tiles_in_radius` (`aoe` stands for Area of Effect).

---

## ActionModalState: a marker for auto-closing states

Some states (inventory screens, targeting cursors, ...) should return the player
to normal gameplay automatically after a successful action. In Part 10,
`handle_events` identified these states by listing them explicitly:

```python
elif isinstance(self.engine.game_state, (InventoryUseState, InventoryDropState)):
    self.engine.game_state = MainGameState(self.engine)
```

Adding targeting states would mean extending that tuple every time. Instead,
we are going to introduce a shared base class that expresses the intent once.
Add it to `game/game_states.py`, just before `InventoryState`:

```python
class ActionModalState(GameState):
    """State that returns to the main game after a successful action."""
```

Any state that inherits from `ActionModalState` closes automatically after a successful action.

Update `InventoryState` from Part 10 to inherit from it:

```diff
-class InventoryState(GameState):
+class InventoryState(ActionModalState):
```

And update the isinstance check in `GameState.handle_events`:

```diff
-elif isinstance(self.engine.game_state, (InventoryUseState, InventoryDropState)):
+elif isinstance(self.engine.game_state, ActionModalState):
     self.engine.game_state = MainGameState(self.engine)
```

Adding a new modal state in the future requires no changes to `handle_events`.

!!! tip "Run it now"
    If you run the game now, it should play exactly as at the end of Part 10: this was a refactor, so nothing visible changes. Once an enemy has hurt you, open the inventory with `i`, drink a potion, and check that the overlay still closes by itself. Do it again with `d` to drop an item. Running the game after a refactor like this one is a good habit: if something broke, you know it was this small change.

---

## SelectIndexState: cursor base class

This part builds `SingleRangedAttackState`, a cursor that selects a single tile. Part 12 adds `AreaRangedAttackState`, a cursor that highlights the area a spell will hit. Both share cursor movement, keyboard shortcuts, and mouse-click logic. `SelectIndexState` holds that common behavior, so each concrete state only needs to implement `on_index_selected`.

Before writing the class, add the cursor navigation constants to `game/data/keys.py`:

```diff
 KEY_QUIT_GAME   = tcod.event.KeySym.ESCAPE
 KEY_EXIT        = tcod.event.KeySym.ESCAPE
+KEY_SELECT      = {tcod.event.KeySym.RETURN, tcod.event.KeySym.KP_ENTER}
+
+CURSOR_FAST     = tcod.event.Modifier.LSHIFT | tcod.event.Modifier.RSHIFT  # x5
+CURSOR_FASTER   = tcod.event.Modifier.LCTRL  | tcod.event.Modifier.RCTRL   # x10
```

`KEY_EXIT` already exists from Part 10 and closes any modal overlay (menus, cursors, dialogs), so the cursor reuses it. We only add `KEY_SELECT`, `CURSOR_FAST`, and `CURSOR_FASTER`.

Now add to `game/game_states.py`:

```python
class SelectIndexState(ActionModalState):
    """Base for states that ask the player to select a map tile."""

    def __init__(self, engine: Engine) -> None:
        super().__init__(engine)
        player = self.engine.player
        engine.mouse_location = player.x, player.y

    def on_render(self, console: tcod.console.Console) -> None:
        super().on_render(console)

        x, y = self.engine.mouse_location
        if self.engine.game_map.in_bounds(x, y):
            console.bg[x, y] = colors.WHITE
            console.fg[x, y] = colors.BLACK

    def event_keydown(self, event: tcod.event.KeyDown) -> Action | None:
        key = event.sym
        if key in keys.MOVE_KEYS:
            modifier = 1
            if event.mod & keys.CURSOR_FAST:
                modifier *= 5
            if event.mod & keys.CURSOR_FASTER:
                modifier *= 10

            x, y = self.engine.mouse_location
            dx, dy = keys.MOVE_KEYS[key]
            x = max(0, min(x + dx * modifier, self.engine.game_map.width - 1))
            y = max(0, min(y + dy * modifier, self.engine.game_map.height - 1))
            self.engine.mouse_location = x, y

            return None

        if key in keys.KEY_SELECT:
            x, y = self.engine.mouse_location
            if self.engine.game_map.in_bounds(x, y):
                return self.on_index_selected(x, y)

            return None

        if key == keys.KEY_EXIT:
            self.engine.game_state = MainGameState(self.engine)
            return None

        return super().event_keydown(event)

    def event_mousebuttondown(self, event: tcod.event.MouseButtonDown) -> Action | None:
        x, y = event.integer_position
        if self.engine.game_map.in_bounds(x, y) and event.button == 1:
            return self.on_index_selected(x, y)

        return None

    def on_index_selected(self, x: int, y: int) -> Action | None:
        raise NotImplementedError()
```

The cursor starts at the player's position. Each key press moves it one tile; with Shift held it moves 5 tiles, with Ctrl 10, and with both 50, which helps on large maps. Enter or left-click confirms the selection. Both check `in_bounds` first: the mouse can rest on the panel below the map, and `mouse_location` follows it there, so Enter could otherwise confirm a tile that does not exist.

Escape cancels targeting and returns to normal gameplay.

---

## SingleRangedAttackState

When the player confirms a tile, the targeting state builds an `ItemAction` that carries the item and the chosen tile. So first give `ItemAction` a `target_pos` parameter in `game/actions.py`:

```diff
 class ItemAction(Action):

-    def __init__(self, item: Item) -> None:
+    def __init__(self, item: Item, target_pos: tuple[int, int] | None = None) -> None:
         super().__init__()
         self.item = item
+        self.target_pos = target_pos
```

`perform` is unchanged from Part 9: it still asserts `isinstance(entity, Actor)` before calling `activate`. Items that need no target, such as the health potion, simply leave `target_pos` as `None`.

Then add `ItemAction` to the imports at the top of `game/game_states.py`:

```diff
 from game.actions import (
     Action,
     BumpAction,
     DropItem,
     EscapeAction,
+    ItemAction,
     PickupAction,
     WaitAction,
 )
```

And add the state:

```python
class SingleRangedAttackState(SelectIndexState):
    """Asks the player to select a single target tile for an item."""

    def __init__(self, engine: Engine, item: Item) -> None:
        super().__init__(engine)
        self.item = item

    def on_index_selected(self, x: int, y: int) -> Action | None:
        return ItemAction(self.item, target_pos=(x, y))
```

The state only knows which item is waiting for a target. It does not know what the item does: `activate()` reads `target_pos` and applies the effect, as for any other item.

---

## Adding scroll constants

Two new sprites and two new colors. Both scrolls share the same `~` glyph, but each gets its own named constant so they can be retextured independently.

Extend `game/data/sprites.py`:

```diff
 HEALTH_POTION = "!"
+
+CONFUSION_SCROLL = "~"
+LIGHTNING_SCROLL = "~"
```

Extend `game/data/colors.py`:

```diff
 HEALTH_POTION       = Color(127,   0, 255)
+
+CONFUSION_SCROLL    = Color(207,  63, 255)
+LIGHTNING_SCROLL    = Color(255, 255,   0)
```

---

## TargetRequest: asking for a target

The most direct approach to targeting is to override `get_action()`, install the cursor state as a side effect, and return nothing:

```python
    # naive approach: side effect, no return value
    def get_action(self, _consumer, engine):
        from game.game_states import SingleRangedAttackState
        engine.game_state = SingleRangedAttackState(...)
        # returns None implicitly; the method appears to do nothing
```

It runs, but it has two problems:

- `get_action()` is declared `-> Action | None` but uses `None` as a signal for "I already handled it." A caller reading the signature has no idea a state was just installed.
- `consumable.py` is part of the game model: it decides what an item does. `game_states.py` is the user interface: it reads keys and draws the screen. Today the user interface depends on the model, never the other way round. The naive version adds a dependency in the opposite direction, so the two layers would depend on each other, and the consumable could only be used where a screen and a cursor exist.

The fix is to let `get_action()` return a second kind of value: a *request*. An action changes the world; a request only asks the player for more data. The consumable creates the request, and a game state reads it and opens the cursor. The model never imports from the user interface.

Add the class to `game/actions.py`, after `DropItem`:

```python
class TargetRequest:
    """Asks the player to pick a target before an item can be used."""

    def __init__(self, item: Item, prompt: str) -> None:
        self.item   = item
        self.prompt = prompt
```

`TargetRequest` does not inherit from `Action`, on purpose. It has no `perform()`, so it can never reach `take_turn()`: the type checker rejects it, and the engine never spends a turn on something that does nothing.

`get_action()` in `game/entities/components/consumable.py` can now return either kind of value. Import `TargetRequest` and widen the return type:

```diff
-from game.actions import ItemAction
+from game.actions import (
+    ItemAction,
+    TargetRequest,
+)
```

```diff
-    def get_action(self, _consumer: Actor, _engine: Engine) -> Action | None:
+    def get_action(self, _consumer: Actor, _engine: Engine) -> Action | TargetRequest | None:
```

Now the game state that receives the value must sort it. Add a `use_item()` method to `GameState` in `game/game_states.py`, after `handle_events()`:

```python
    def use_item(self, item: Item) -> Action | None:
        request = item.consumable.get_action(self.engine.player, self.engine)
        if not isinstance(request, TargetRequest):
            return request

        MessageLog.add_message(request.prompt, colors.NEEDS_TARGET)
        self.engine.game_state = SingleRangedAttackState(self.engine, request.item)
        return None
```

An `Action` goes back to `handle_events()`, which runs it with `take_turn()`. A `TargetRequest` shows its prompt and opens the cursor; the method returns `None`, so no turn passes. The turn passes later, when the player confirms a tile and the cursor returns its `ItemAction`.

Add `TargetRequest` to the `game.actions` imports of `game_states.py`:

```diff
     ItemAction,
     PickupAction,
+    TargetRequest,
     WaitAction,
 )
```

Add the prompt color to `game/data/colors.py`:

```python
NEEDS_TARGET          = Color(63, 255, 255)
```

And let the inventory use the new method:

```diff
 class InventoryUseState(InventoryState):
     ...
     def on_item_selected(self, item: Item) -> Action | None:
-        return item.consumable.get_action(self.engine.player, self.engine)
+        return self.use_item(item)
```

!!! note "If you did Part 10 Exercise 3"
    Your item hotkeys in `MainGameState.event_keydown()` also call `get_action()`. Change that line to `return self.use_item(item)` too, so a hotkey can open the cursor.

---

## ConfusedEnemy AI

`ConfusedEnemy` picks a random direction. Like the critical hits of Part 7 Exercise 2, it rolls with `dice.rng`, the generator for everything random during play, so a run can be played again from its seed.

!!! note "If you skipped Part 7 Exercise 2"
    Create `game/dice.py`:

    ```python
    from __future__ import annotations

    import random

    rng = random.Random()
    ```

    And seed it in `main.py`, right after the seed is printed:

    ```diff
    +from game import dice
     from game.data import colors
    ```

    ```diff
         print(f"Game seed: {seed}")
    +    dice.rng.seed(f"{seed}:dice")
    ```

    The map generator keeps its own generator, so a seed always builds the same dungeon. `f"{seed}:dice"` gives the dice a seed of their own, taken from the game seed: `random.seed()` always turns the same string into the same number.

`game/entities/components/ai.py` needs the dice. `ConfusedEnemy` also writes to the message log, so it needs `MessageLog` (if you did Part 7 Exercise 3, Part 8 already added it, together with `from game.data import colors`; keep a single copy):

```diff
+from game import dice
 from game.actions import BumpAction, MovementAction
 from game.entities.components.base_component import ActorComponent
+from game.message_log import MessageLog
```

Then add the class:

```python
class ConfusedEnemy(BaseAI):

    def __init__(
        self,
        entity: Actor,
        previous_ai: BaseAI | None,
        turns_remaining: int,
    ) -> None:
        super().__init__()
        self.entity = entity
        self.previous_ai = previous_ai
        self.turns_remaining = turns_remaining

    def perform(self, engine: Engine, entity: Actor) -> None:
        if self.turns_remaining <= 0:
            MessageLog.add_message(
                f"The {entity.name} is no longer confused."
            )
            entity.ai = self.previous_ai

        else:
            direction_x, direction_y = dice.rng.choice(
                [
                    (-1, -1), (0, -1), (1, -1),
                    (-1,  0),          (1,  0),
                    (-1,  1), (0,  1), (1,  1),
                ]
            )
            self.turns_remaining -= 1
            BumpAction(direction_x, direction_y).perform(engine, entity)
```

A confused enemy picks a random direction each turn. If that direction happens to point at the player, `BumpAction` turns the step into an attack; this is intended, since a confused orc is still dangerous at close range. When the confusion expires, it restores its previous AI.

!!! info "Why does `ConfusedEnemy` receive `entity` in `__init__`?"
    Every other component gets its `entity` set externally after creation (`component.entity = self` in `Actor.__init__`). `ConfusedEnemy` is different because it is created during play, not when the game starts. The target actor is already known at construction time, so passing `entity` directly and assigning `self.entity = entity` in `__init__` is the right approach here.

---

## Two new consumables

Both go in `game/entities/components/consumable.py`, next to `HealingConsumable`.

### LightningDamageConsumable (auto-target nearest)

```python
class LightningDamageConsumable(Consumable):

    def __init__(self, damage: float) -> None:
        self.damage = damage

    def activate(self, _action: ItemAction, engine: Engine, consumer: Actor) -> None:
        target = None
        closest_distance = float("inf")

        for actor in engine.game_map.actors:
            if actor is not consumer and engine.game_map.visible[actor.x, actor.y]:
                distance = consumer.distance(actor.x, actor.y)
                if distance <= closest_distance:
                    target = actor
                    closest_distance = distance

        if target:
            MessageLog.add_message(
                f"A lightning bolt strikes the {target.name} for {self.damage:.1f} damage!",
                colors.PLAYER_ATTACK,
            )
            target.fighter.take_damage(self.damage)
            self.consume()

        else:
            raise Impossible("No enemy in sight to strike.")
```

`LightningDamageConsumable` finds the nearest visible actor and damages it directly, with no player input. If no enemy is in sight, it raises `Impossible` and the scroll is not consumed.

The search starts with `float("inf")`, a number larger than any distance, so the first visible actor always becomes the first candidate. The scroll has no range of its own: what you can see is already close, because the field of view (Part 4) has a radius of 8 tiles. A range shorter than that would be a hidden rule. The scroll would refuse to strike an orc that is clearly on screen, and the player would have no way to know why.

!!! info "Spells ignore defense"
    The scroll calls `take_damage()` directly and does not go through `melee_attack()`, so the target's defense has no effect: the number on the scroll is the damage the target takes. The fireball scroll in Part 12 works the same way.

    This is a deliberate choice, and a common one: in many games magic goes through armor. If you want spells to be resisted, add a separate stat such as magic resistance instead of reusing `defense`, and apply it with one of the formulas in [Appendix 1](append-1.md).

### ConfusionConsumable (cursor targeting)

The confusion effect needs `ConfusedEnemy`. Import it at the top of `consumable.py`:

```diff
 from game.data import colors
+from game.entities.components.ai import ConfusedEnemy
 from game.entities.components.base_component import ItemComponent
```

Add the color of the confusion message to `game/data/colors.py`, after `NEEDS_TARGET`:

```python
STATUS_EFFECT_APPLIED = Color(63, 255, 63)
```

Then add the consumable to `consumable.py`:

```python
class ConfusionConsumable(Consumable):

    def __init__(self, number_of_turns: int) -> None:
        self.number_of_turns = number_of_turns

    def get_action(self, _consumer: Actor, _engine: Engine) -> TargetRequest:
        return TargetRequest(
            item   = self.entity,
            prompt = "Select an enemy.",
        )

    def activate(self, action: ItemAction, engine: Engine, consumer: Actor) -> None:
        if action.target_pos is None:
            raise Impossible("You need to select a target")

        if not engine.game_map.visible[action.target_pos]:
            raise Impossible("You cannot target an area you cannot see.")

        target = engine.game_map.get_actor_at(*action.target_pos)

        if not target:
            raise Impossible("You must select an enemy to target.")

        if target is consumer:
            raise Impossible("You cannot confuse yourself!")

        MessageLog.add_message(
            f"The eyes of the {target.name} look vacant, as it starts to stumble around!",
            colors.STATUS_EFFECT_APPLIED,
        )
        if isinstance(target.ai, ConfusedEnemy):
            target.ai.turns_remaining = self.number_of_turns
        else:
            target.ai = ConfusedEnemy(
                entity          = target,
                previous_ai     = target.ai,
                turns_remaining = self.number_of_turns,
            )
        self.consume()
```

If the target is already confused, a second scroll only restarts its count. Wrapping a `ConfusedEnemy` in another one would make the outer one announce "no longer confused" and then hand the orc back to the inner one, which keeps it stumbling.

`get_action()` now returns a request. Unlike the naive version, it never touches `engine`, so the parameter keeps its underscore. `GameState.use_item()` reads the returned `TargetRequest`, shows the prompt, and installs the state; the consumable does none of that work.

## game/entities/factories.py: add scrolls

!!! note "If you skipped Part 10 Exercises 2, 3 or 4"
    This section reuses Part 10 exercises. **Exercise 2** added `BackpackConsumable` and the `backpack_scroll` template: if you skipped it, omit the `BackpackConsumable` import and the `backpack_scroll` line in `item_chances`. **Exercise 3** added the `key` parameter to `Item`: if you skipped it, omit the `key=` lines on each scroll and the `keys.py` hotkey additions below. **Exercise 4** gave those hotkeys named constants: if you did Exercise 3 but not 4, write raw values (`key=tcod.event.KeySym.C`) instead of the `keys.*` constants, and skip the `keys.py` diff below.

Add the scroll hotkeys to `keys.py`:

```diff
 # Part-10. Exercise 4: Item hotkey constants and key_label
-HEALTH_POTION   = tcod.event.KeySym.H
-BACKPACK_SCROLL = tcod.event.KeySym.B
+HEALTH_POTION    = tcod.event.KeySym.H
+BACKPACK_SCROLL  = tcod.event.KeySym.B
+CONFUSION_SCROLL = tcod.event.KeySym.C
+LIGHTNING_SCROLL = tcod.event.KeySym.L
```

```python
from game.data import colors, keys, sprites
from game.entities.components.consumable import (
    BackpackConsumable,  # Part-10. Exercise 2: Backpack growing scroll
    ConfusionConsumable,
    HealingConsumable,
    LightningDamageConsumable,
    TreasureConsumable,
)

confusion_scroll = Item(
    char       = sprites.CONFUSION_SCROLL,
    color      = colors.CONFUSION_SCROLL,
    name       = "Confusion Scroll",
    consumable = ConfusionConsumable(number_of_turns=10),
    # Part-10. Exercise 3: Persistent item keys
    key        = keys.CONFUSION_SCROLL,     # Part-10. Exercise 4: Item hotkey constants and key_label
)

lightning_scroll = Item(
    char       = sprites.LIGHTNING_SCROLL,
    color      = colors.LIGHTNING_SCROLL,
    name       = "Lightning Scroll",
    consumable = LightningDamageConsumable(damage=30.0),
    # Part-10. Exercise 3: Persistent item keys
    key        = keys.LIGHTNING_SCROLL,      # Part-10. Exercise 4: Item hotkey constants and key_label
)
```

Each scroll pairs a sprite and color constant with its consumable. The parameters set the default difficulty values: confusion lasts 10 turns, lightning deals 30 damage.

`item_chances` already exists from Part 9 with `health_potion`, `chest`, and `backpack_scroll`. Extend it with the two new scroll types:

```diff
 item_chances = [
-    (health_potion, 40),
-    (chest,         60),
-    (backpack_scroll, 20),  # Part-10. Exercise 2: Backpack growing scroll
+    (health_potion,    40),
+    (chest,            60),
+    (backpack_scroll,  20),  # Part-10. Exercise 2: Backpack growing scroll
+    (confusion_scroll, 15),
+    (lightning_scroll, 15),
 ]
```

Because `place_entities` already reads `factories.item_chances` via `zip`, the map generator picks up the new items without any changes.

!!! tip "Run it now"
    If you run the game now, you can check almost all of the work. Scrolls (`~`) appear on the floor in two colors. Pick up a lightning scroll, walk within a few tiles of an enemy, and use it: the nearest visible enemy is struck. Try it with no enemy in sight, too: you get a message and keep the scroll.

    Then use a confusion scroll: a white cursor appears on your tile. Move it onto an enemy with the movement keys and press Enter. Clicking with the mouse does nothing yet: `handle_events()` ignores mouse clicks. The next section connects them.

---

## Mouse clicks in GameState.handle_events

The targeting states respond to mouse clicks. Add the `MouseButtonDown` case to the `match` block in `GameState.handle_events()` and a default stub method to `GameState`:

```diff
         case tcod.event.MouseMotion():
             self.engine.mouse_location = event.integer_position

+        case tcod.event.MouseButtonDown():
+            action = self.event_mousebuttondown(event)  # pylint: disable=assignment-from-none

         case tcod.event.KeyDown():
             action = self.event_keydown(event)  # pylint: disable=assignment-from-none
```

The new line needs the same pylint comment as the `event_keydown` line below it: the base `event_mousebuttondown` always returns `None`, and pylint cannot see that subclasses override it.

```python
    def event_mousebuttondown(self, _event: tcod.event.MouseButtonDown) -> Action | None:
        return None
```

---

## Testing Part 11

Run the game with `uv run main.py` (or `python main.py`):

- [ ] `~` scrolls appear on the floor in two colors (purple and yellow)
- [ ] Using a lightning scroll from the inventory (`i`, then its letter) strikes the nearest visible enemy
- [ ] With no enemy in sight, the lightning scroll shows a message and stays in the inventory
- [ ] Using a confusion scroll opens a targeting cursor (white highlight on the player's tile)
- [ ] The cursor moves one tile per key press, 5 tiles with Shift, and 10 with Ctrl; it also follows the mouse
- [ ] Moving the cursor to an enemy and pressing Enter (or clicking it) confuses it; it wanders randomly for ~10 turns
- [ ] Pressing Escape during targeting cancels, returns to normal play, and keeps the scroll
- [ ] Using a scroll removes it from the inventory

If all of this works, Part 11 is complete. The cursor can only point at one tile so far. Part 12 teaches it to show a whole area, and adds a spell that needs one: the fireball.

---

## Summary

The targeting system is now in place. Key additions:

- **`ActionModalState`**: marks the states that close by themselves after a successful action
- **`SelectIndexState`**: cursor movement + confirm/cancel
- **`SingleRangedAttackState`**: the targeting state for spells with a single target; on confirm it returns an `ItemAction` with the chosen tile
- **`TargetRequest`**: returned by `get_action()` when an item needs a target; it carries the item and the prompt, and it is not an `Action`
- **`GameState.use_item()`**: passes an `Action` on, or turns a `TargetRequest` into a targeting state
- **`ConfusedEnemy`**: temporary AI swap with countdown
- Two scroll types covering auto-target and single-target

**Current architecture**:

- Targeting states are temporary input states layered on top of normal gameplay
- Targeting consumables return a `TargetRequest`; `use_item()` installs the state and shows the prompt, with no involvement from the consumable
- Only real actions reach `Engine.take_turn()`: opening the cursor takes no turn, confirming the target does
- `ItemAction` carries both the selected item and optional target position
- AI can be swapped at runtime, as with `ConfusedEnemy`
- Dependency direction is strictly one-way: `game_states` → `actions` ← `consumable`

**Local Class Diagram**:

![classes](images/classes/part11_local_classes.png)

**File structure**:

```text
main.py
game/
├── __init__.py
├── actions.py                  ← modified
├── dice.py                     ← new if you skipped Part 7 Exercise 2
├── engine.py
├── exceptions.py
├── hud.py
├── game_states.py              ← modified
├── message_log.py
├── data/
│   ├── __init__.py
│   ├── colors.py               ← modified
│   ├── keys.py                 ← modified
│   └── sprites.py              ← modified
├── entities/
│   ├── __init__.py
│   ├── entity.py               ← modified
│   ├── factories.py            ← modified
│   ├── render_order.py
│   └── components/
│       ├── __init__.py
│       ├── ai.py               ← modified
│       ├── base_component.py
│       ├── consumable.py       ← modified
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

Each exercise adds a new scroll. Register it the same way this part registered the spell scrolls: a sprite, a color, a template in `factories.py`, and an entry in `item_chances`. If you did Part 10 Exercises 3 and 4, give it a hotkey too. Name the templates `mapping_scroll`, `drain_scroll`, and `teleport_scroll`: Part 18 refers to them by those names when it rebuilds the item table.

??? note "Reference: registering the three scrolls"
    The listings register all three scrolls at once. Register each one after you write its class, so `factories.py` never imports a class that does not exist yet. Without Part 10 Exercise 3, leave out the `key` lines. With Exercise 3 but not Exercise 4, write the raw key instead of the constant, for example `key = tcod.event.KeySym.M`.

    `game/data/sprites.py`:

    ```diff
     LIGHTNING_SCROLL = "~"
    +MAPPING_SCROLL   = "~"  # Part-11. Exercise 1: Scroll of mapping
    +DRAIN_SCROLL     = "~"  # Part-11. Exercise 2: Drain scroll
    +TELEPORT_SCROLL  = "~"  # Part-11. Exercise 3: Teleport scroll
    ```

    `game/data/colors.py`:

    ```diff
     LIGHTNING_SCROLL    = Color(255, 255,   0)
    +MAPPING_SCROLL      = Color(127, 191, 255)  # Part-11. Exercise 1: Scroll of mapping
    +DRAIN_SCROLL        = Color(127, 255,  63)  # Part-11. Exercise 2: Drain scroll
    +TELEPORT_SCROLL     = Color(255,  63, 191)  # Part-11. Exercise 3: Teleport scroll
    ```

    `game/data/keys.py` (only with Part 10 Exercises 3 and 4). `D` already drops items, so the drain scroll uses `R`:

    ```diff
     LIGHTNING_SCROLL = tcod.event.KeySym.L
    +MAPPING_SCROLL   = tcod.event.KeySym.M  # Part-11. Exercise 1: Scroll of mapping
    +DRAIN_SCROLL     = tcod.event.KeySym.R  # Part-11. Exercise 2: Drain scroll
    +TELEPORT_SCROLL  = tcod.event.KeySym.T  # Part-11. Exercise 3: Teleport scroll
    ```

    `game/entities/factories.py`, the imports:

    ```diff
         ConfusionConsumable,
    +    DrainConsumable,  # Part-11. Exercise 2: Drain scroll
         HealingConsumable,
         LightningDamageConsumable,
    +    MappingConsumable,  # Part-11. Exercise 1: Scroll of mapping
    +    TeleportConsumable,  # Part-11. Exercise 3: Teleport scroll
         TreasureConsumable,
    ```

    The templates, after `lightning_scroll`:

    ```python
    # Part-11. Exercise 1: Scroll of mapping
    mapping_scroll = Item(
        char       = sprites.MAPPING_SCROLL,
        color      = colors.MAPPING_SCROLL,
        name       = "Mapping Scroll",
        consumable = MappingConsumable(),
        # Part-10. Exercise 3: Persistent item keys
        key        = keys.MAPPING_SCROLL,       # Part-10. Exercise 4: Item hotkey constants and key_label
    )

    # Part-11. Exercise 2: Drain scroll
    drain_scroll = Item(
        char       = sprites.DRAIN_SCROLL,
        color      = colors.DRAIN_SCROLL,
        name       = "Drain Scroll",
        consumable = DrainConsumable(damage=20.0),
        # Part-10. Exercise 3: Persistent item keys
        key        = keys.DRAIN_SCROLL,         # Part-10. Exercise 4: Item hotkey constants and key_label
    )

    # Part-11. Exercise 3: Teleport scroll
    teleport_scroll = Item(
        char       = sprites.TELEPORT_SCROLL,
        color      = colors.TELEPORT_SCROLL,
        name       = "Teleport Scroll",
        consumable = TeleportConsumable(),
        # Part-10. Exercise 3: Persistent item keys
        key        = keys.TELEPORT_SCROLL,      # Part-10. Exercise 4: Item hotkey constants and key_label
    )
    ```

    And the spawn table:

    ```diff
         (lightning_scroll, 15),
    +    (mapping_scroll,   15),  # Part-11. Exercise 1: Scroll of mapping
    +    (drain_scroll,     15),  # Part-11. Exercise 2: Drain scroll
    +    (teleport_scroll,  15),  # Part-11. Exercise 3: Teleport scroll
     ]
    ```

1. **Scroll of mapping**:

    Add a `MappingConsumable` that reveals the whole floor's layout. The design catch is *what* to reveal: the map starts as solid wall, so `explored[:] = True` would also draw all the rock between rooms that no corridor ever reaches. Instead, track which tiles were actually **dug** during generation, in a boolean array filled as rooms and tunnels are dug, and reveal only those.

    The second catch is making the map last. If you did Part 4's fading memory (Exercise 4), `update_fov()` rebuilds `explored` from `memory` on every turn, so anything the scroll adds to `explored` disappears on the next turn, or a few turns later if you also refresh `memory`. A magic map should stay: keep a second array with the tiles the scroll revealed, and include it when `update_fov()` rebuilds `explored`. If you skipped that exercise, `explored` never fades and revealing it once is enough.

    ??? note "Reference implementation"
        Two new arrays in `GameMap.__init__` (`game/map/game_map.py`): the tiles dug during generation, and the tiles a scroll has revealed:

        ```diff
         self.explored = np.full((width, height), fill_value=False, order="F")

        +# Part-11. Exercise 1: Scroll of mapping
        +self.mapped_tiles = np.full((width, height), fill_value=False, order="F")
        +self.revealed     = np.full((width, height), fill_value=False, order="F")
        ```

        An `outer` property on `RectangularRoom` (`game/map/map_generator.py`), the room's bounding box including its surrounding walls:

        ```python
        # Part-11. Exercise 1: Scroll of mapping
        @property
        def outer(self) -> tuple[slice, slice]:
            """The room's bounding box including surrounding walls as numpy slices."""
            return slice(self.x1, self.x2 + 1), slice(self.y1, self.y2 + 1)
        ```

        Fill `mapped_tiles` as `generate_dungeon` digs. When a room is dug:

        ```diff
         dungeon.tiles[new_room.inner] = tile_types.floor
        +dungeon.mapped_tiles[new_room.outer] = True  # Part-11. Exercise 1: Scroll of mapping
        ```

        ...and in the tunnel loop, the tile plus its eight neighbors, so the tunnel walls show too:

        ```diff
         dungeon.tiles[x, y] = tile_types.floor
        +dungeon.mapped_tiles[x-1:x+2, y-1:y+2] = True  # Part-11. Exercise 1: Scroll of mapping
        ```

        `open_diagonal_gaps` digs tiles too, so it marks the same 3x3 area around each one:

        ```diff
         if top_left and bottom_right and not top_right and not bottom_left:
             dungeon.tiles[x + 1, y] = tile_types.floor
        +    dungeon.mapped_tiles[x:x+3, y-1:y+2] = True  # Part-11. Exercise 1: Scroll of mapping
         elif top_right and bottom_left and not top_left and not bottom_right:
             dungeon.tiles[x + 1, y + 1] = tile_types.floor
        +    dungeon.mapped_tiles[x:x+3, y:y+3] = True  # Part-11. Exercise 1: Scroll of mapping
        ```

        The consumable in `game/entities/components/consumable.py`. No targeting is needed, so the base `get_action()` works as-is:

        ```python
        # Part-11. Exercise 1: Scroll of mapping
        class MappingConsumable(Consumable):

            def activate(self, _action: ItemAction, engine: Engine, _consumer: Actor) -> None:
                engine.game_map.revealed |= engine.game_map.mapped_tiles
                engine.game_map.explored |= engine.game_map.mapped_tiles

                MessageLog.add_message(
                    "The scroll reveals the layout of this floor!",
                    colors.STATUS_EFFECT_APPLIED,
                )
                self.consume()
        ```

        With fading memory, `update_fov()` (`game/engine.py`) keeps the revealed tiles explored:

        ```diff
         else:
             # Part-4. Exercise 4: Fading memory
             self.game_map.memory[self.game_map.visible] = self.memory_duration
        -    self.game_map.explored[:] = self.game_map.memory > 0
        +    # Part-11. Exercise 1: Scroll of mapping
        +    self.game_map.explored[:] = (self.game_map.memory > 0) | self.game_map.revealed
        ```

        Only the layout is revealed for good. Monsters and items still appear only when you see them, and ordinary memory still fades as before.

2. **Drain scroll**:

    Add a `DrainConsumable(damage: float)` that returns a `TargetRequest` from `get_action()` with prompt `"Select a target to drain."`. The scroll drains HP from the target and transfers the same amount to the player. Compute the actual amount once, capped at what the target has left so a dying enemy cannot over-heal you, and reuse it on both sides: read the target's HP before the hit and set `amount_drained = min(self.damage, target.fighter.hp)`. Apply it with `target.fighter.take_damage(amount_drained)` and `consumer.fighter.heal(amount_drained)` (heal is itself capped at max HP). Show two messages: one for the damage dealt and one for the HP recovered.

    In `activate()`, first check that the target tile is visible, as the confusion scroll does. Then combine target validation into a single guard (this also prevents targeting corpses with `ai is None`):

    ```python
    if not target or target is consumer or target.ai is None:
        raise Impossible("You must select an enemy to target.")
    ```

    The scroll needs no range of its own: like `LightningDamageConsumable`, it reaches any enemy in sight.

    ??? note "Reference implementation"
        In `game/entities/components/consumable.py`:

        ```python
        # Part-11. Exercise 2: Drain scroll
        class DrainConsumable(Consumable):

            def __init__(self, damage: float) -> None:
                self.damage = damage

            def get_action(self, _consumer: Actor, _engine: Engine) -> TargetRequest:
                return TargetRequest(
                    item   = self.entity,
                    prompt = "Select a target to drain.",
                )

            def activate(self, action: ItemAction, engine: Engine, consumer: Actor) -> None:
                if action.target_pos is None:
                    raise Impossible("You need to select a target")

                if not engine.game_map.visible[action.target_pos]:
                    raise Impossible("You cannot target an area you cannot see.")

                target = engine.game_map.get_actor_at(*action.target_pos)

                if not target or target is consumer or target.ai is None:
                    raise Impossible("You must select an enemy to target.")

                amount_drained = min(self.damage, target.fighter.hp)

                MessageLog.add_message(
                    f"You drain {amount_drained:.1f} HP from the {target.name}!",
                    colors.PLAYER_ATTACK,
                )
                target.fighter.take_damage(amount_drained)

                amount_recovered = consumer.fighter.heal(amount_drained)
                MessageLog.add_message(
                    f"You recover {amount_recovered:.1f} HP!",
                    colors.HEALTH_RECOVERED,
                )
                self.consume()
        ```

        The damage message comes before `take_damage()`, so if the hit kills the target, its death message appears after the drain message, in the order things happened.

3. **Teleport scroll**:

    Add a `TeleportConsumable` that returns a `TargetRequest` from `get_action()` with prompt `"Select a destination."`. The destination must be in bounds, explored, and walkable (`game_map.tiles["walkable"][x, y]`). Reject the tile you are standing on, too: teleporting there would waste the scroll. With that case out of the way, any blocking entity on the destination is another actor:

    ```python
    if game_map.get_blocking_entity_at(x, y) is not None:
        raise Impossible("You cannot teleport onto another actor.")
    ```

    Once the destination passes every check, move the player there with `consumer.place(x, y, game_map)` and log the teleport.

    ??? note "Reference implementation"
        In `game/entities/components/consumable.py`:

        ```python
        # Part-11. Exercise 3: Teleport scroll
        class TeleportConsumable(Consumable):

            def get_action(self, _consumer: Actor, _engine: Engine) -> TargetRequest:
                return TargetRequest(
                    item   = self.entity,
                    prompt = "Select a destination.",
                )

            def activate(self, action: ItemAction, engine: Engine, consumer: Actor) -> None:
                if action.target_pos is None:
                    raise Impossible("You need to select a target")

                x, y = action.target_pos
                game_map = engine.game_map

                if not game_map.in_bounds(x, y):
                    raise Impossible("You cannot teleport out of the map.")

                if (x, y) == (consumer.x, consumer.y):
                    raise Impossible("You are already there.")

                if not game_map.explored[x, y]:
                    raise Impossible("You cannot teleport to a place you have not explored.")

                if not game_map.tiles["walkable"][x, y]:
                    raise Impossible("You cannot teleport into a wall.")

                if game_map.get_blocking_entity_at(x, y) is not None:
                    raise Impossible("You cannot teleport onto another actor.")

                consumer.place(x, y, game_map)
                for item in engine.game_map.get_items_at(consumer.x, consumer.y):
                    item.consumable.on_contact(engine=engine, consumer=consumer)
                MessageLog.add_message("You teleport!", colors.STATUS_EFFECT_APPLIED)
                self.consume()
        ```

        The loop after `place()` is the auto-collect step explained in the tip below.

!!! tip "Auto-collect and teleport"
    `TeleportConsumable` calls `consumer.place()` directly, which bypasses the `on_contact` check in `MovementAction`. A player who teleports onto a chest will not pick it up automatically unless you add the same call after `consumer.place()`:

    ```diff
         consumer.place(x, y, game_map)
    +    for item in engine.game_map.get_items_at(consumer.x, consumer.y):
    +        item.consumable.on_contact(engine=engine, consumer=consumer)
         MessageLog.add_message("You teleport!", ...)
    ```

    The message is logged *after* the contact loop so that "You found X gold!" appears before "You teleport!" in the log.
