# Part 25: Animations

In **Part 23** and **Part 24** the player got weapons, armor, and an inventory that shows them. Nothing on the screen moves, though: a fireball is a line in the message log and some hit point math. This part makes things move, starting with the lightning bolt.

**Part 26** builds on this part and makes every hit visible. **Part 27** adds ranged combat, and its arrows are one more kind of animation.

---

## What You Will Build

By the end of Part 25, the lightning scroll draws a jagged line to its target before it does damage. While the line grows, the game waits: the damage, the message, and the enemy turns come after it, so the screen always shows what really happened. Behind that one effect there is a whole system: a main loop that can draw frames on its own, a list of animations, and a turn that can stop in the middle.

## Learning goals

In this part we will:

- Make the main loop draw frames on its own while something is animating, and sleep again when nothing is
- Build a projectile animation that advances with real time, not with frames
- Delay the effect of a spell until its animation ends, with an `on_finish` callback
- Split the turn so the enemies act only after the player's animations end
- Keep animations out of the save file, even when the window closes in the middle of one

!!! info "Where you stand"
    This part splits `Engine.take_turn()` and rewrites the end of `GameState.handle_events()`. They hold code from two earlier exercises: fading memory (Part 4 Exercise 4) and the autosave (Part 16 Exercise 1). The listings keep the marked lines of fading memory, and a note shows where the autosave goes; if you skipped one of those exercises, omit its lines. The fireball and confusion scrolls keep working at once until Part 26, and the scrolls from the Part 11 exercises (mapping, drain, teleport) keep working as before, with no animation.

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [Constants, sprites, and colors](#constants-sprites-and-colors). You can come back here at any time, even after you finish the tutorial, when you know the game from the inside and some of these ideas will mean more.

### A loop that waits

Since Part 1, the main loop does three things: draw the screen, wait for an event, handle it. The wait is `tcod.event.wait()`, and it **blocks**: the program sleeps inside that call until the player presses a key or moves the mouse. Between two key presses no code runs, and no frame is drawn.

For a turn-based game this is a good thing. The game is idle almost all the time, and a loop that only wakes up for input costs nothing while the player thinks. An animation needs the opposite: new frames without any input, many times per second.

The solution is a loop with two speeds:

- While something is animating, the loop calls `tcod.event.wait(timeout=...)`. That call returns after a short time even if no event arrived, so the loop can draw the next frame.
- When nothing is animating, the loop calls `wait()` with no timeout, as today, and sleeps until the player acts.

Each frame, the animations move forward by the time that passed since the previous frame. This time is called **delta time**. An animation that moves by time, and not by "one step per frame", takes the same real time on a fast computer and on a slow one.

### Show first, or apply first?

When the player reads a lightning scroll, two things must happen: the orc loses hit points, and the screen shows the bolt. There are two ways to order them:

- **Apply now, animate on top.** The damage happens at once, as today, and the bolt plays over the result. It is simple, but the screen lies for a moment: the orc is already a corpse, and the message log already says so, while the lightning is still on its way.
- **Animate first, apply at the end.** The bolt plays first, and the damage happens when it ends. What you see always matches the state of the game.

We use the second way. It costs more work, because the rest of the turn must wait for the animation. If the enemies acted at once, an orc that the lightning is about to kill would still get its attack. So the turn is split into steps, and each step waits until the animations of the step before it end:

```text
player acts ──► animations ──► enemy turns ──► animations ──► end of the turn
                (if any)       (if the          (if any)       death check, memory,
                               player lives)                   FOV, level up
```

One rule keeps this simple: **check now, apply on arrival**. Everything that can say "no" happens at once: the checks that raise `Impossible`, `consume()`, and the turn cost. Only the effect itself and its messages wait for the animation. If no enemy is in sight, the player learns it at once, and no scroll is lost.

When several animations start in the same step, they play together, each one starting a moment after the one before it. In Part 27, three archers shoot three arrows in the same turn: you can tell the arrows apart, and the whole turn takes about half a second. This is still a turn-based game: every decision was made before the animations started; they only show what happened in that turn.

!!! info "The classic dilemma"
    Many roguelike players hold a key down to cross a known floor, or press keys faster than any animation can play. For them, every animation that blocks the game is a delay they did not ask for. That is why many traditional roguelikes keep animations very short, or let the player disable them. NetHack, for example, has a `runmode` option that decides how much of a run the screen shows.

    Our answer has two parts. The animations are short: a projectile never flies for more than a third of a second. And one constant, `ANIMATION_DURATION_SCALE`, makes all of them shorter, or disables them with `0.0`. A player who wants to play fast can set it to zero, and the game follows exactly the same rules, only without the waiting.

---

## Constants, sprites, and colors

You will not see any animation until the lightning section. Until then, every step must leave the game playing exactly as at the end of Part 24; the "Run it now" box after the turn split checks that.

Add the animation constants to `game/data/config.py`, before the combat section:

```python
# Animations
FRAME_TIME               = 1 / 60  # seconds between frames while animating
PROJECTILE_SPEED         = 20.0    # tiles per second
PROJECTILE_MAX_DURATION  = 0.33    # seconds
ANIMATION_STAGGER        = 0.05    # seconds between the starts of two animations
ANIMATION_DURATION_SCALE = 1.0     # 0.0 resolves every animation at once
```

`FRAME_TIME` is the longest the loop waits for an event before it draws the next frame while something moves. The real gap between frames can be shorter (a key press ends the wait) or longer (drawing takes time), which is why the animations measure real time instead of counting frames. It has nothing to do with how long an animation lasts: that comes from the next three constants, and `ANIMATION_DURATION_SCALE` multiplies all of them. These are constants, not a menu option; a player who wants faster animations edits one number.

A projectile is drawn with one glyph. The lightning bolt (and the arrows of Part 27) use a glyph that follows the direction of each step. Add them to `game/data/sprites.py`:

```python
# Projectile sprites, by direction of travel
PROJECTILE_HORIZONTAL = "-"
PROJECTILE_VERTICAL   = "|"
PROJECTILE_RISING     = "/"
PROJECTILE_FALLING    = "\\"
```

The backslash is written twice because a single `\` starts an escape sequence in a Python string; the string still holds one character.

Add the color of the bolt to `game/data/colors.py`, after the equipment colors. Part 26 adds more colors to this block:

```python
# Animation colors
LIGHTNING_BOLT       = Color(255, 255,   0)
```

---

## The animation base class

Create `game/animations.py`. Every animation has the same life: it waits for its start, plays for some time, and then ends. When it ends, it calls a function it received when it was created, `on_finish`. That function is where a spell does its damage.

```python
from __future__ import annotations

import math
from collections.abc import Callable
from typing import TYPE_CHECKING, ClassVar

import tcod.los
from tcod.console import Console

from game.data import config, sprites
from game.data.colors import Color

if TYPE_CHECKING:
    from game.map.game_map import GameMap


class Animation:
    """A short visual effect. When it ends, it calls on_finish."""

    def __init__(self, duration: float, on_finish: Callable[[], None] | None = None) -> None:
        self.duration  = duration
        self.on_finish = on_finish
        self.delay     = 0.0
        self.elapsed   = 0.0
        self.visible   = True

    @property
    def started(self) -> bool:
        return self.elapsed >= self.delay

    @property
    def time_left(self) -> float:
        return max(0.0, self.delay + self.duration - self.elapsed)

    @property
    def progress(self) -> float:
        """0.0 when the animation starts, 1.0 when it ends."""
        if self.duration <= 0.0:
            return 1.0

        return min(1.0, max(0.0, (self.elapsed - self.delay) / self.duration))

    def finish(self) -> None:
        if self.on_finish is not None:
            self.on_finish()

    def is_visible(self, game_map: GameMap) -> bool:
        raise NotImplementedError()

    def render(self, console: Console, game_map: GameMap) -> None:
        raise NotImplementedError()
```

The attributes describe the life of the animation:

- `elapsed` counts the seconds since the animation was added. The list of animations, later in this part, moves it forward on every frame.
- `delay` is how long the animation waits before it starts. The list of animations sets it, and also `visible`: whether the player can see the animation.
- `time_left` is the time until the animation ends. The list uses it to find the animation that ends first.
- `progress` turns the time into a number from `0.0` to `1.0`. The subclasses only use `progress`, so they never deal with seconds or delays.
- `finish()` runs `on_finish`. The list calls it once, when the animation ends.

`on_finish` has the type `Callable[[], None]`: a function that takes no arguments and returns nothing. The callback receives nothing, because it already knows its target when it is created.

`is_visible()` and `render()` are for the subclasses, like `Consumable.activate()` since Part 9. Each subclass knows which tiles it covers, so it decides whether the player can see it, and how to draw it.

---

## Projectile

A projectile is a glyph that flies in a straight line. `tcod.los.bresenham` gives us the tiles of that line, as it did for the tunnels in Part 3 and the line-of-sight checks in Part 12. Add a helper and the class to `game/animations.py`:

```python
def _projectile_char(dx: int, dy: int) -> str:
    if dy == 0:
        return sprites.PROJECTILE_HORIZONTAL

    if dx == 0:
        return sprites.PROJECTILE_VERTICAL

    # The y axis points down, so dx == dy moves down and to the right
    if dx == dy:
        return sprites.PROJECTILE_FALLING

    return sprites.PROJECTILE_RISING


class Projectile(Animation):
    """A glyph that flies in a straight line from start to end."""

    def __init__(
        self,
        start: tuple[int, int],
        end: tuple[int, int],
        color: Color,
        char: str | None = None,
        trail: bool = False,
        on_finish: Callable[[], None] | None = None,
    ) -> None:
        self.path: list[list[int]] = tcod.los.bresenham(start, end).tolist()
        distance = len(self.path) - 1
        super().__init__(
            duration  = min(distance / config.PROJECTILE_SPEED, config.PROJECTILE_MAX_DURATION),
            on_finish = on_finish,
        )
        self.color = color
        self.char  = char
        self.trail = trail

    def is_visible(self, game_map: GameMap) -> bool:
        return any(game_map.visible[x, y] for x, y in self.path)

    def render(self, console: Console, game_map: GameMap) -> None:
        if len(self.path) < 2:
            return

        # path[0] is the shooter's own tile, so the flight starts at index 1
        index = min(len(self.path) - 1, 1 + int(self.progress * (len(self.path) - 1)))
        first = 1 if self.trail else index
        for i in range(first, index + 1):
            x, y = self.path[i]
            previous_x, previous_y = self.path[i - 1]
            if game_map.visible[x, y]:
                char = self.char or _projectile_char(x - previous_x, y - previous_y)
                console.print(x, y, char, fg=self.color)
```

`bresenham` returns a numpy array with one row per tile; `.tolist()` turns it into a plain list of `[x, y]` pairs, which is easier to index and to unpack.

The duration follows one rule: up to a certain distance, every projectile flies at the same speed, `PROJECTILE_SPEED`. Past that distance, it flies faster, so that no shot takes longer than `PROJECTILE_MAX_DURATION`. With the values above, the limit starts at about 7 tiles. One fixed duration for every shot would look wrong: a short shot would crawl, and a long one would be almost invisible.

`render()` does not move the glyph one tile per frame. It computes the tile from `progress`, so the position depends only on the time that has passed. On a slow frame, the glyph jumps two tiles instead of falling behind.

A projectile with its own `char` always draws that glyph; in Part 26, the fireball passes `*`. Without one, the glyph comes from the step that reached the tile: a step to the right draws `-`, a diagonal step up and to the right draws `/`.

With `trail=True`, the projectile does not draw only its head: it draws every tile from the shooter to the head, so it leaves a line behind it. The lightning bolt uses it. A line that is not exactly straight or diagonal mixes steps of two kinds, so it looks jagged, like `-/-/-`; for lightning, that is exactly the look we want. The arrows of Part 27 leave no trail, so you can tell the two apart at once.

The path is computed once, when the projectile is created. If a monster steps into the line while the projectile flies, the projectile does not change its path. In this part nothing can move during a flight; Part 27 says what that means for arrows.

---

## The list of animations

The game needs one place that holds every animation that is still playing. Add the `Animations` class at the end of `game/animations.py`:

```python
class Animations:
    """Every animation that has not finished yet."""

    playing: ClassVar[list[Animation]] = []

    @classmethod
    def add(cls, animation: Animation, game_map: GameMap) -> None:
        animation.visible = animation.is_visible(game_map)
        animation.delay   = len(cls.playing) * config.ANIMATION_STAGGER
        cls.playing.append(animation)

    @classmethod
    def update(cls, delta_time: float) -> None:
        if config.ANIMATION_DURATION_SCALE <= 0.0:
            time_budget = math.inf
        else:
            time_budget = delta_time / config.ANIMATION_DURATION_SCALE

        while cls.playing:
            # min() returns the first of equal values, so ties end in the order they were added
            next_to_end = min(cls.playing, key=lambda animation: animation.time_left)
            step = next_to_end.time_left
            # Time that nobody can see costs no real time
            if any(animation.visible for animation in cls.playing):
                if step > time_budget:
                    for animation in cls.playing:
                        animation.elapsed += time_budget
                    return
                time_budget -= step

            for animation in cls.playing:
                animation.elapsed += step

            cls.playing.remove(next_to_end)
            next_to_end.finish()

    @classmethod
    def finish_all(cls) -> None:
        cls.update(math.inf)

    @classmethod
    def render(cls, console: Console, game_map: GameMap) -> None:
        for animation in cls.playing:
            if animation.visible and animation.started:
                animation.render(console, game_map)
```

`Animations` is a static class with its state at class level, like `MessageLog` since Part 8, and for one more reason here. Part 14 saves the active state with `pickle`, and everything that the state can reach ends up in the save file. The callbacks of the animations are lambdas, and Part 14 showed that `pickle` cannot save lambdas. A class attribute is not reachable from any state, so the list never goes into a save file.

`add()` sets two things:

- **When the animation starts.** Each new animation waits `ANIMATION_STAGGER` seconds more than the one before it. Animations that start together play at the same time, but you can still tell them apart.
- **Whether the player can see it.** `render()` only draws the visible animations. An invisible one still goes into the list with its full duration, so it ends at the same moment of the turn as if you could see it.

!!! warning "Never call `on_finish` from `add()`"
    For an invisible animation, it is tempting to skip the list and call `on_finish` at once. Do not do it.

    Picture a monster that shoots at you from outside your view during the enemy turns. If its arrow applied its damage at once, it would hit you in the middle of the enemy loop, and the enemies after it would see a different game. With the rule "every animation goes into the list", every effect lands at the same point of the turn, whether you see it or not. It is also what makes `ANIMATION_DURATION_SCALE = 0.0` safe: faster animations, or no animations, never change the rules.

`update()` does not add the delta time to every animation in one go. It moves the time forward to the animation that ends first, calls its `on_finish`, and repeats until the time of the frame (the **time budget**) runs out. So each effect lands when its animation ends on the screen, in the same order on every computer.

The simple version, "add the delta time to every animation, then finish the ones that ended", would let the frames decide the order. Picture two arrows: a long one that starts first, and a short one that starts a moment later and lands first. With short frames, the short arrow ends first. With one long frame (a slow computer, or the window closing), both end in the same frame and finish in list order: the long arrow first. With 1 HP left, the frame rate would decide which archer kills you.

A few details:

- `min()` returns the first of equal values, so animations that end together run their callbacks in the order they were added.
- A callback can add a new animation (in Part 26, the lightning bolt adds a flash when it arrives). It goes into the list, and the `while` loop sees it at once.
- `ANIMATION_DURATION_SCALE` divides the time budget instead of changing the durations. With `2.0`, the time runs half as fast. With `0.0`, the budget has no limit, and everything ends in one call, in the same order.
- When no visible animation is left, a step costs nothing from the budget, so the player never waits for an animation they cannot see. If invisible animations had a duration of zero instead, an effect from outside your view would always land first.

`finish_all()` is `update()` with no time limit. It ends every animation, including the ones that the callbacks add while it runs, in the same order as when they play. It is for the window closing in the middle of an animation, at the end of this part.

---

## Draw frames without input

Now the loop. A state must be able to say two things: whether it needs frames without input, and what happens to it when time passes. Add both to `BaseGameState` in `game/game_states.py`:

```diff
 class BaseGameState:

+    @property
+    def frame_timeout(self) -> float | None:
+        """Seconds to wait for input before the next frame. None waits for input."""
+        return None
+
+    def update(self, _delta_time: float) -> BaseGameState:
+        return self
+
     def handle_events(self, event: tcod.event.Event) -> BaseGameState:
```

Every state that exists today keeps the defaults: it waits for input, and time changes nothing. Only the animation state, a few sections below, overrides them.

In `main.py`, import `time`:

```diff
 import logging
 import math
+import time
 from collections.abc import Callable
```

Then replace `run()`. The zoom and the window lines from Part 22 stay as they are; if you did the exercises of Part 22, keep their lines too:

```python
def run(
    state: BaseGameState,
    context: tcod.context.Context,
    tileset: tcod.tileset.Tileset,
    on_exit: Callable[[BaseGameState], None] | None = None,
) -> None:
    """Drive the game state machine until SystemExit. Calls on_exit(state) before re-raising."""
    preferred_zoom = fit_window(context, tileset)
    zoom           = min(preferred_zoom, max_zoom(context, tileset))
    console        = new_console(context, zoom)
    try:
        previous_time = time.monotonic()
        while True:
            now           = time.monotonic()
            delta_time    = now - previous_time
            previous_time = now

            state = state.update(delta_time)

            console.clear()
            state.on_render(console = console)
            context.present(console)

            timeout = state.frame_timeout
            for event in tcod.event.wait(timeout=timeout):
                event = context.convert_event(event)
                if isinstance(event, tcod.event.WindowResized):
                    zoom    = min(preferred_zoom, max_zoom(context, tileset))
                    console = new_console(context, zoom)
                    continue

                change = zoom_change(event)
                if change:
                    preferred_zoom = max(config.ZOOM_MIN, min(zoom + change, max_zoom(context, tileset)))
                    zoom           = preferred_zoom
                    console        = new_console(context, zoom)
                    continue

                state = state.handle_events(event)

            # Time spent waiting for the player must not count as animation time
            if timeout is None:
                previous_time = time.monotonic()

    except SystemExit:
        if on_exit is not None:
            on_exit(state)
        raise
```

Each pass of the loop now does four things: measure the time, update the state, draw, and wait.

`time.monotonic()` returns a time in seconds that only moves forward. The normal clock (`time.time()`) can jump when the system changes its time, for example with an internet time update; `monotonic()` never does, so it is the right clock for measuring short intervals.

`tcod.event.wait(timeout=None)` is the same blocking wait as before. With a number, it returns after that many seconds even if no event arrived, and the loop draws the next frame.

The last two lines fix a subtle problem. The player thinks for two minutes, then reads a scroll. On the next pass, `now - previous_time` would be two minutes, and the new animation would receive all of that time in its first `update()`: it would end before the player sees a single frame. Time spent in a blocking wait is time the player was thinking, not time the animations were playing, so the clock starts again after it.

---

## Split the turn

Since Part 6, `Engine.take_turn()` plays a whole turn in one call: the player's action, the enemy turns, the memory, and the FOV. Then `GameState.handle_events()` checks death, victory, and level-up. We cut the turn into steps, so that the game can stop between them and play the animations.

### Three steps in the engine

In `game/engine.py`, `take_turn()` becomes two methods: `start_turn()`, the player's action, and `end_turn()`, what happens after everybody has acted. The enemy turns between them already have their own method:

```diff
-    def take_turn(self, action: Action) -> bool:
+    def start_turn(self, action: Action) -> bool:
+        """Perform the player's action. Return False if it took no turn."""
         try:
             action.perform(self, self.player)

         except Impossible as ex:
             MessageLog.add_message(str(ex), colors.INVALID)
             return False

         self.run_stats.turns += 1
-
-        if self.player.is_alive:
-            self.handle_enemy_turns()
+        return True

+    def end_turn(self) -> None:
         # Part-4. Exercise 4: Fading memory
         if self.fading_memory:
             self.update_memory()

         self.update_fov()  # recompute after every action
-        return True
```

The `is_alive` check moves into `handle_enemy_turns()`, so that every caller gets it. The player can die from their own fireball, and then the enemies must not act:

```diff
     def handle_enemy_turns(self) -> None:
+        if not self.player.is_alive:
+            return
+
         for actor in list(self.game_map.actors):
```

`take_turn()` stays, built from the three steps. Import `Animations` at the top of the file:

```diff
 from game.actions import Action
+from game.animations import Animations
 from game.camera import Camera
```

and add the method again, before `start_turn()`:

```python
    def take_turn(self, action: Action) -> bool:
        """Play a whole turn in one call. Animations end at once, without waiting."""
        if not self.start_turn(action):
            return False

        Animations.finish_all()
        self.handle_enemy_turns()
        Animations.finish_all()
        self.end_turn()
        return True
```

The game no longer calls it: in the next section, `GameState` runs the three steps itself, with a pause between them. `take_turn()` is for code that wants a whole turn at once and shows nothing, such as a test or a bot (Part 6). `finish_all()` applies every pending effect in the same order as on the screen, so a turn played this way ends exactly like a turn that the player watched.

### The steps in GameState

The new code needs the list of animations, so first import `Animations` at the top of `game/game_states.py`:

```diff
+from game.animations import Animations
 from game.data import colors, config, keys
```

and `Callable`, for the type of a step:

```diff
 import textwrap
+from collections.abc import Callable
 from typing import TYPE_CHECKING, ClassVar
```

Then replace the end of `handle_events()`:

```diff
-        if action is None or not self.engine.take_turn(action):
+        if action is None or not self.engine.start_turn(action):
             return self

-        if not self.engine.player.is_alive:
-            new_state = GameOverState(self.engine)
-            new_state.on_enter()
-            return new_state
-
-        if self.engine.won:
-            new_state = VictoryState(self.engine)
-            new_state.on_enter()
-            return new_state
-
-        if self.engine.player.level.requires_level_up:
-            return LevelUpState(self.engine)
-
-        if isinstance(self, ActionModalState):
-            return MainGameState(self.engine)
-
-        return self
+        return self.play_animations(then=self.run_enemy_turns)
```

The removed lines do not go away; they move into new methods. Add these three methods to `GameState`, right after `handle_events()`:

```python
    def play_animations(self, then: Callable[[], BaseGameState]) -> BaseGameState:
        """Play the pending animations, if any, and then call `then`."""
        # End now what needs no real time, so a key pressed right after the action is not lost
        Animations.update(0.0)
        if Animations.playing:
            return AnimationState(self.engine, on_done=then)

        return then()

    def run_enemy_turns(self) -> BaseGameState:
        self.engine.handle_enemy_turns()
        return self.play_animations(then=self.finish_turn)

    def finish_turn(self) -> BaseGameState:
        self.engine.end_turn()

        if not self.engine.player.is_alive:
            new_state = GameOverState(self.engine)
            new_state.on_enter()
            return new_state

        if self.engine.won:
            new_state = VictoryState(self.engine)
            new_state.on_enter()
            return new_state

        if self.engine.player.level.requires_level_up:
            return LevelUpState(self.engine)

        if isinstance(self, ActionModalState):
            return MainGameState(self.engine)

        return self
```

Read the three methods as the diagram from the Background: player action, animations, enemy turns, animations, end of the turn. `play_animations()` is the step in the middle. If there is nothing to play, it calls the next step at once, and the turn runs exactly as before. If there is something to play, it returns an `AnimationState` and gives it the next step to call when the animations end.

Its first line calls `update()` with no time at all. That ends every animation that needs no real time: all of them when `ANIMATION_DURATION_SCALE` is `0.0`, and the ones that nobody can see. Without that line, the game would still pass through `AnimationState` for one frame, and `AnimationState` ignores keys (you will see why below). Read a scroll and press another key quickly: `tcod.event.wait()` can return both keys together, and the second one would be lost, even though nothing animates.

The order of the checks stays the same. The death check stays in `finish_turn()`, after every animation, so "You died!" never appears while an effect is still on its way.

!!! tip "A method as a value"
    `self.run_enemy_turns` without parentheses does not call the method. It is a **bound method**: a value that holds both the function and the object it belongs to. Calling it later with `then()` is the same as calling `self.run_enemy_turns()`.

    So when `AnimationState` calls `on_done()`, the method runs on the state that started the turn, not on the `AnimationState`. In `finish_turn()`, `self` is still the `MainGameState` or the `InventoryUseState` of before, and `isinstance(self, ActionModalState)` and `return self` work as they always did.

!!! note "If you did Part 16 Exercise 1"
    The autosave lines move to `finish_turn()`, between the victory check and the level-up check. `floors_before` was a local variable of `handle_events()`, and `finish_turn()` runs later, after the animations. So it becomes an attribute of the state, which `finish_turn()` can still read, because it runs on the same state:

    ```diff
    -        floors_before = len(self.engine.game_world.floors)  # Part-16. Exercise 1: Autosave on a new floor
    +        self.floors_before = len(self.engine.game_world.floors)  # Part-16. Exercise 1: Autosave on a new floor
             if action is None or not self.engine.start_turn(action):
    ```

    ```diff
             # Part-16. Exercise 1: Autosave on a new floor
    -        if len(self.engine.game_world.floors) > floors_before:
    +        if len(self.engine.game_world.floors) > self.floors_before:
                 self.autosave()
    ```

    Create the attribute in `GameState.__init__()` too, so that every state has it from the start:

    ```diff
         def __init__(self, engine: Engine) -> None:
             self.engine = engine
    +        self.floors_before = 0  # Part-16. Exercise 1: Autosave on a new floor
    ```

Now the state that plays the animations. Add `AnimationState` to `game/game_states.py`, after `GameOverState`:

```python
class AnimationState(GameState):
    """Plays the pending animations, then continues the turn. Ignores input."""

    def __init__(self, engine: Engine, on_done: Callable[[], BaseGameState]) -> None:
        super().__init__(engine)
        self.on_done = on_done

    @property
    def frame_timeout(self) -> float | None:
        return config.FRAME_TIME

    def update(self, delta_time: float) -> BaseGameState:
        Animations.update(delta_time)
        if Animations.playing:
            return self

        return self.on_done()

    def handle_events(self, event: tcod.event.Event) -> BaseGameState:
        if isinstance(event, tcod.event.Quit):
            raise SystemExit()

        if isinstance(event, tcod.event.MouseMotion):
            self.engine.update_mouse_location(event.integer_position)

        return self

    def on_render_world(self, world: tcod.console.Console) -> None:
        super().on_render_world(world)
        Animations.render(world, self.engine.game_map)
```

This is the only state that overrides the two new hooks:

- `frame_timeout` returns `FRAME_TIME`, so the loop keeps drawing frames while this state is active.
- `update()` advances the animations. When the list is empty, it calls the next step of the turn and returns the state that step returns: a `GameState`, a new `AnimationState` (if the enemies added animations), `GameOverState`, or `LevelUpState`.

`handle_events()` ignores every key and every mouse click. Only `Quit` (closing the window) still works. A key pressed during an animation is dropped, not stored for later, so the player never acts on a screen that does not show the result of the last turn yet. Mouse motion is the exception: it changes nothing in the game, and if we dropped it, the panel would show the name of a tile the pointer has already left when the animation ends.

`on_render_world()` calls `GameState.on_render_world()`, which draws the map, and then the animations on top. The animations use map coordinates, so they go on the world console, like the targeting cursor in Part 21. The camera then copies them to the screen with the rest of the view. `AnimationState` does not draw the screen of the state that started the turn: if the player reads a scroll from the inventory, the inventory closes while the spell plays.

`GameState.play_animations()` uses `AnimationState`, which is defined further down in the same file. That works for the same reason that `finish_turn()` can create a `LevelUpState`: Python looks up the name when the method runs, not when the class is defined.

!!! tip "Run it now"
    If you run the game now, it should play exactly as at the end of Part 24. Nothing adds animations yet, so `play_animations()` always calls the next step at once. Walk, fight an orc, read a scroll, and press keys quickly: every key should act at once, with no delay. If you load an old save, it works too; nothing in the save file changed.

---

## Lightning: the bolt first, damage after

Now the first animation the player can see. In `game/entities/components/consumable.py`, import the animations:

```diff
 from game.actions import (
     AreaTargetRequest,
     ItemAction,
     TargetRequest,
 )
+from game.animations import Animations, Projectile
 from game.data import colors
```

Then change `LightningDamageConsumable.activate()`. The search for a target stays the same; what changes is what happens once the target is found:

```diff
     def activate(self, _action: ItemAction, engine: Engine, consumer: Actor) -> None:
         ...
-        if target:
-            MessageLog.add_message(
-                f"A lightning bolt strikes the {target.name} for {self.damage:.1f} damage!",
-                colors.PLAYER_ATTACK,
-            )
-            target.fighter.take_damage(self.damage, attacker=consumer)
-            self.consume()
-
-        else:
-            raise Impossible("No enemy in sight to strike.")
+        if target is None:
+            raise Impossible("No enemy in sight to strike.")
+
+        self.consume()
+        Animations.add(
+            Projectile(
+                start     = (consumer.x, consumer.y),
+                end       = (target.x, target.y),
+                color     = colors.LIGHTNING_BOLT,
+                trail     = True,
+                on_finish = lambda: self.strike(target, consumer),
+            ),
+            engine.game_map,
+        )
+
+    def strike(self, target: Actor, consumer: Actor) -> None:
+        if not target.is_alive:
+            return
+
+        MessageLog.add_message(
+            f"A lightning bolt strikes the {target.name} for {self.damage:.1f} damage!",
+            colors.PLAYER_ATTACK,
+        )
+        target.fighter.take_damage(self.damage, attacker=consumer)
```

`activate()` now follows the rule from the Background. It checks (no target raises `Impossible`), it consumes the scroll, and it adds the bolt. The damage and its message move to `strike()`, which the bolt calls when it reaches the target. The lambda remembers `target` and `consumer` after `activate()` returns. A function that keeps the variables of the place where it was created is called a *closure*.

The `is_alive` guard at the top of `strike()` matters for every effect that arrives late. The target was alive when the spell started, but it may be dead when the effect arrives: in Part 27, two arrows can fly at the same monster in the same turn. The animation still plays to the end, even over a corpse. What must not happen twice is `take_damage()`: it calls `die()` every time the hit points reach zero, so a second hit would log a second death message and give the XP a second time.

!!! tip "Run it now"
    If you run the game now, read a lightning scroll with two enemies in sight. A yellow line grows from you to the nearest one, and only when it arrives does the message log show the strike and the damage. The bolt kills most monsters at once; the other enemy acts after the bolt, never during it. Try pressing keys while the animation plays: nothing happens. Read a second scroll if you have one, and watch the order again: bolt, message, enemy turn.

    The target's tile does not change when the bolt hits it; Part 26 makes the hit visible.

---

## Closing the window during an animation

One problem is left. Since Part 14, closing the window saves the game, and `save_game()` in `main.py` saves the active state. If the player closes the window while a lightning bolt flies, the active state is an `AnimationState`. Two things would go wrong:

- The animations are not in the save file (that was the point of keeping them in a class attribute), so the bolt's damage would be lost. Once the archers of Part 27 arrive, closing the window would become a way to dodge an arrow.
- The rest of the turn (the enemy turns and the end of the turn) would never run.

The fix: before saving, finish the turn at once, without animations. Add this method to `AnimationState`:

```python
    def finish_now(self) -> BaseGameState:
        """Apply every pending effect and the rest of the turn without animating."""
        state: BaseGameState = self
        while isinstance(state, AnimationState):
            Animations.finish_all()
            state = state.on_done()

        return state
```

`finish_all()` runs every pending callback, so the damage lands. `on_done()` runs the next step of the turn, which may start another `AnimationState` (the enemies' animations), so the loop repeats until the turn is complete. The result is the state the game would have reached by itself.

In `main.py`, import `AnimationState`:

```diff
 from game.game_states import (
     ActionModalState,
+    AnimationState,
     BaseGameState,
     GameOverState,
     GameState,
     MainGameState,
     MainMenuState,
     PopupMessageState,
 )
```

And finish the turn before `save_game()` checks the state:

```diff
 def save_game(state: BaseGameState) -> None:
+    if isinstance(state, AnimationState):
+        state = state.finish_now()
+
     while isinstance(state, PopupMessageState):
```

If a pending effect kills the player (your own fireball can do it, once Part 26 animates it), `finish_now()` returns a `GameOverState`. Its `on_enter()` deletes the save file, and `save_game()` does not write a new one, exactly as if the player had watched the animation to the end.

---

## Testing Part 25

Run the game with `uv run main.py` (or `python main.py`):

- [ ] Without scrolls, the game plays as at the end of Part 24, and every key acts at once
- [ ] A lightning scroll draws a line to the nearest visible enemy, and the message and the damage come after the line arrives
- [ ] A lightning scroll with no enemy in sight shows "No enemy in sight to strike." and the scroll stays in the inventory
- [ ] The fireball and confusion scrolls work at once, as in Part 24
- [ ] Keys pressed during an animation do nothing
- [ ] The enemies act after the animation, never during it
- [ ] With `ANIMATION_DURATION_SCALE = 0.0` in `config.py`, nothing animates, and the lightning bolt does the same damage, in the same order, as with animations
- [ ] Close the window while a lightning bolt flies, then continue the game: the damage was applied, and the turn is over

If all of this works, Part 25 is complete.

---

## Summary

The game can now show things moving, and what you see always matches what happened. Key additions:

- **A loop with two speeds**: `run()` waits with a timeout only while the active state asks for frames (`frame_timeout`), and advances it by real time (`update(delta_time)`)
- **`game/animations.py`**: the `Animation` base class and `Projectile`, driven by `progress`, plus the `Animations` list, kept in class state so it never reaches a save file
- **Deferred effects**: the lightning scroll checks and consumes at once, and applies its damage in an `on_finish` callback, with an `is_alive` guard because the target was chosen in advance
- **A split turn**: the engine has three steps, `start_turn()`, `handle_enemy_turns()`, and `end_turn()`; `GameState` runs them through `play_animations()`, `run_enemy_turns()`, and `finish_turn()`, connected by `AnimationState`, so the enemies act only after the player's animations end. `take_turn()` still plays a whole turn in one call, for tests and bots
- **Safe exit**: `finish_now()` completes the turn before `save_game()` writes the file

**Local Class Diagram**:

![classes](images/classes/part25_local_classes.png)

**File structure**:

```text
main.py                         ← modified
game/
├── __init__.py
├── actions.py
├── animations.py               ← new
├── camera.py
├── dice.py
├── engine.py                   ← modified
├── exceptions.py
├── game_world.py
├── hud.py
├── game_states.py              ← modified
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
