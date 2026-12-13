# Part 12d: A Camera for Bigger Maps

Every floor of our dungeon has the same size: exactly the part of the window above the panel. In this part we remove that limit. The first floors become small, the deep ones grow larger than the window, and a camera follows the player through them.

---

## What You Will Build

By the end of this part, the dungeon grows as you go down. The first floor is a small map in the center of the window. Each floor is 10% wider and 10% taller than the one above, and from floor 5 the map no longer fits: the view moves with the player and stops at the edges of the map. The panel and the menus stay where they are, and the mouse and the targeting cursor still point at the right tile.

![Floor 9, larger than the window, with rooms cut by the edges of the view](images/part_12d_big_floor.png)

## Learning goals

In this part we will:

- Separate two kinds of position: where something is on the map, and where it is on the screen
- Draw the whole map on a console of its own, and copy the visible part to the screen
- Give the rows of the panel a single source in the configuration
- Write a small `Camera` class that follows the player
- Convert the mouse position from the screen to the map, in one single place
- Keep the targeting cursor inside the view
- Give each floor its own size with a formula

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [Try to break it](#try-to-break-it). You can come back here at any time, even after you finish the tutorial.

### Map coordinates and screen coordinates

Until now, a position was just a pair of numbers. The player at `(70, 35)` on the map was also drawn at `(70, 35)` on the screen. With a map larger than the window, those become two different positions:

- **Map coordinates** say where something *is*. The game works with them: movement, field of view, pathfinding, spells.
- **Screen coordinates** say where something is *drawn*. The window works with them: the console we show, and the mouse.

The **view** is the part of the map that we can see, and the **camera** is the object that decides where the view is. Its position is the map tile in the top-left corner of the view:

![The same floor on the map and on the screen, with the view marked on both](images/part_12d_map_and_screen.png)

Going from one to the other is a single addition or subtraction. In the picture, the camera is at `(26, 9)`, so the player at `(70, 35)` on the map appears at `(70 - 26, 35 - 9) = (44, 26)` on the screen.

### A console nobody sees

Part 1 described a console as a buffer: a table of cells in memory. Drawing on it shows nothing until we pass it to `context.present()`. So a console does not need to be the size of the window, and it does not need to be shown at all.

That gives us a simple way to draw a large map. We draw it in map coordinates, on a console as large as the map. Then we copy the rectangle that the camera sees to the console of the screen. This copy is so common in games that it has a name: **blit**, short for *block transfer*.

!!! info "The other way: subtract the camera everywhere"
    We could also draw straight on the screen, only the visible tiles, and subtract the camera position from everything we draw. It is less work for the computer, and it is the right choice for really large worlds.

    But then every line that draws something has to remember the subtraction: the tiles, the monsters, the cursor, the area of a spell, and everything you add later. Forget one, and it appears in the wrong place.

    With our map sizes, drawing a whole frame takes less than one millisecond on a normal computer, so we choose the simpler code.

    But part of its cost grows with the size of the map, not with the size of the screen. At the end of this part, we calculate the tiles only for the part of the map that the camera sees, and then their cost no longer depends on the size of the map.

    Only the loop over the entities still covers the whole floor: with thousands of them, that would matter. The usual answer is called **spatial partitioning**: for example, a grid of rectangles, each with a list of the entities inside it, so that drawing only looks at the rectangles in the view.

### How classic roguelikes did it

Rogue (1980) ran on terminals of 80 columns and 24 rows, and each level had to fit in one screen. Many roguelikes still keep their levels that small on purpose: you see the whole battlefield at once.

Moria (1983) made its levels several screens wide. Its successor Angband shows one section of the map at a time, and changes to the next one when the player comes near the edge. An option keeps the player in the center instead, as our camera does.

---

## Try to break it

!!! info "Where you stand"
    This part starts from the end of Part 12c. Some listings show lines from earlier exercises (marked with comments like `# Part-4. Exercise 1`). If you skipped an exercise, skip its lines too.

Before we remove a limit, let us see it. In `game/data/config.py`, make the map wider than the window:

```diff
 # Map generation
-MAP_WIDTH             = 80
+MAP_WIDTH             = 120
 MAP_HEIGHT            = 44
```

Start a new game, and it stops at the first frame:

```text
ValueError: could not broadcast input array from shape (120,44) into shape (80,44)
```

`GameMap.render()` asks numpy to copy 120 columns of tiles into a console that has 80. The code has always assumed that the map fits in the window.

Change `MAP_WIDTH` back to `80`. We first prepare the drawing code, and then we try again.

---

## A console for the world

Today one method, `Engine.render()`, draws the map and the panel on the same console. But the map belongs to the world and the panel belongs to the screen, so we separate them.

In `game/engine.py`, the method keeps only the panel, and gets a name that says so:

```diff
-    def render(self, console: Console) -> None:
+    def render_hud(self, console: Console) -> None:
-        self.game_map.render(console)
-
         hud.render_panel(console=console)
```

The rest of the method does not change.

The map gets a console of its own, and the engine keeps it between frames. It has the size of the map, and the map changes only when we take the stairs or load a game, so there is no reason to create it again in every frame. In `Engine.__init__()`, the engine starts without one:

```diff
         self.player = player
+        self._world_console: Console | None = None
```

and a new method, before `render_hud()`, gives it to whoever asks:

```diff
+    def world_console(self) -> Console:
+        """Return a console as large as the current map, reused between frames."""
+        game_map = self.game_map
+        world    = self._world_console
+        if world is None or (world.width, world.height) != (game_map.width, game_map.height):
+            world = Console(game_map.width, game_map.height, order="F")
+            self._world_console = world
+
+        return world
+
     def render_hud(self, console: Console) -> None:
```

The console is created only the first time, and again when its size no longer matches: we are then on another floor. We do not need to clear it between frames. `GameMap.render()` writes the character and both colors of every tile, so it erases the previous frame, monsters included.

Now the map moves to `GameState`, in `game/game_states.py`:

```diff
     def on_render(self, console: tcod.console.Console) -> None:
-        self.engine.render(console)
+        world = self.engine.world_console()
+        self.on_render_world(world)
+        world.blit(dest=console)
+
+        self.engine.render_hud(console)
+
+    def on_render_world(self, world: tcod.console.Console) -> None:
+        """Draw what is on the map, in map coordinates."""
+        self.engine.game_map.render(world)
```

Drawing a frame now has three steps:

1. **Draw the world** on its own console, `world`, which has the size of the map.
2. **Copy it** to the screen. `world.blit(dest=console)` copies the whole console to the top-left corner of `console`.
3. **Draw the panel** on the screen, below the map.

### Not in the save file

Part 10b saves the game with pickle, and pickle saves every attribute of the engine, also this console. After compression it is small, so size is not the problem. The problem is that it is a copy of what the next frame draws again anyway, and data that the game can rebuild does not belong in a save file.

`__getstate__()` decides what pickle saves. Add it after `world_console()`:

```diff
+    def __getstate__(self) -> dict[str, object]:
+        """Return the attributes to save, without the world console."""
+        state = self.__dict__.copy()
+        state["_world_console"] = None
+        return state
+
     def render_hud(self, console: Console) -> None:
```

We change a copy of the attributes, so the engine that keeps playing still has its console. When the game loads, `_world_console` is `None`, and the first frame creates a new one.

!!! warning "Old save files break"
    This part adds attributes to the engine: `_world_console` now, and `camera` and `mouse_screen_location` later. A save file without them loads, and then the game crashes with an `AttributeError`.

    Delete `savegames/savegame.sav` before testing, and start a new game at each *Run it now* box of this part. In a released game, a change like this would also break the saves of your players.

### The cursor belongs to the world

The menus call `super().on_render(console)` and then draw their window on top. A window belongs to the screen, so they stay as they are.

The targeting cursor is different: it marks a tile of the map. It has to be drawn on `world`, before the copy. That is why `on_render_world()` is a separate method: a state can add its own drawing to it. In `SelectIndexState`:

```diff
-    def on_render(self, console: tcod.console.Console) -> None:
-        super().on_render(console)
+    def on_render_world(self, world: tcod.console.Console) -> None:
+        super().on_render_world(world)

         x, y = self.engine.mouse_location
         if self.engine.game_map.in_bounds(x, y):
-            console.bg[x, y] = colors.WHITE
-            console.fg[x, y] = colors.BLACK
+            world.bg[x, y] = colors.WHITE
+            world.fg[x, y] = colors.BLACK
```

The area of a spell is also on the map. In `AreaRangedAttackState`, change the start of the method:

```diff
-    def on_render(self, console: tcod.console.Console) -> None:
-        super().on_render(console)
+    def on_render_world(self, world: tcod.console.Console) -> None:
+        super().on_render_world(world)

         x, y = self.engine.mouse_location
         game_map = self.engine.game_map
```

and the line that paints each tile:

```diff
                 alpha = weights[grid_x, grid_y]
                 if alpha > 0:
-                    console.bg[grid_x, grid_y] = self.color.scale(alpha)
+                    world.bg[grid_x, grid_y] = self.color.scale(alpha)
```

This is the rule of the whole part: **what is in the world is drawn on the world; what is on the screen is drawn on the screen**. Whenever you add something new to draw, ask which of the two it belongs to.

!!! tip "Run it now"
    If you run the game now, it looks exactly the same as before, and that is what we want. We changed how the frame is built, not what it shows.

    Open the inventory, and aim a scroll if you have one, to check that the windows, the cursor and the area still appear. A change that should not be visible is easy to check now, and much harder after the next step.

---

## The panel in one place

The camera will need to know how many rows of the screen belong to the map. Today that number is not written anywhere. It hides in the rows of the panel: `hud.py` and `Engine.render_hud()` use `44`, `45`, `46` and `49` directly, and the message log has a height of `5`. They agree only because we wrote them that way.

So the panel gets two constants, in `game/data/config.py`:

```diff
 # HUD layout
+HUD_HEIGHT     = 6
+HUD_Y          = SCREEN_HEIGHT - HUD_HEIGHT  # the first row of the panel
 BAR_WIDTH      = 24
 XP_LEVEL_WIDTH = 4
```

In `game/hud.py`, each function of the panel has a default row, and those rows now come from `HUD_Y`. First `render_panel()`, which paints the background of the panel:

```diff
-def render_panel(console: Console, y: int = 44, height: int = 6) -> None:
+def render_panel(
+    console: Console,
+    y: int      = config.HUD_Y,
+    height: int = config.HUD_HEIGHT,
+) -> None:
```

`render_bar()`, the health bar, one row lower:

```diff
     total_width: int = config.BAR_WIDTH,
-    y: int           = 45,
+    y: int           = config.HUD_Y + 1,
 ) -> None:
```

`render_xp_bar()`, the experience bar, one row lower again:

```diff
     total_width: int      = config.BAR_WIDTH,
-    y: int                = 46,
+    y: int                = config.HUD_Y + 2,
 ) -> None:
```

Last, `render_gold()` and `render_dungeon_level()`, both on the first row:

```diff
     total_width: int = config.BAR_WIDTH,
-    y: int           = 44,
+    y: int           = config.HUD_Y,
 ) -> None:
```

```diff
     dungeon_floor: int,
-    y: int = 44,
+    y: int = config.HUD_Y,
 ) -> None:
```

`Engine.render_hud()` places three more things on the panel. The message log starts on the second row and fills the rest:

```diff
         MessageLog.render(
             console = console,
             x       = config.BAR_WIDTH + 1,
-            y       = 45,
+            y       = config.HUD_Y + 1,
             width   = 40,
-            height  = 5,
+            height  = config.HUD_HEIGHT - 1,
         )
```

The names under the mouse go on the first row:

```diff
             x              = config.BAR_WIDTH + 1,
-            y              = 44,
+            y              = config.HUD_Y,
             mouse_location = self.mouse_location,
```

and the turn counter on the last row of the screen, like the help hint on the other side:

```diff
         # Part-1. Exercise 3: Add a wait action
-        console.print(x=0, y=49, text=f"Turns: {self.run_stats.turns}")
+        console.print(x=0, y=console.height - 1, text=f"Turns: {self.run_stats.turns}")
```

Each row is now the first row of the panel plus its place inside it.

---

## The camera

First, a name for the size of the view, and a check that the view and the panel fit on the screen. In `game/data/config.py`, after the HUD layout:

```diff
 XP_LEVEL_WIDTH = 4

+# Camera: the part of the screen that shows the map
+VIEW_WIDTH  = SCREEN_WIDTH
+VIEW_HEIGHT = SCREEN_HEIGHT - HUD_HEIGHT
+
+assert VIEW_WIDTH <= SCREEN_WIDTH and VIEW_HEIGHT + HUD_HEIGHT <= SCREEN_HEIGHT, (
+    "the view and the HUD panel must fit on the screen"
+)
+
 # Map generation
```

Today the `assert` cannot fail. It is there for the day someone changes one of these numbers by hand: the game then stops at the start with a clear message, and does not draw the map under the panel.

Now the camera itself. It keeps the position of the view, and `follow()` places the target in the center of the view without leaving the map. Create a new file, `game/camera.py`:

```python
from __future__ import annotations


def _view_start(target: int, view_size: int, map_size: int) -> int:
    """Where the view starts on one axis, with the target in the center."""
    return max(0, min(target - view_size // 2, map_size - view_size))


class Camera:
    """The part of the map that is on screen."""

    def __init__(self, width: int, height: int) -> None:
        self.x      = 0
        self.y      = 0
        self.width  = width
        self.height = height

    def follow(self, target_x: int, target_y: int, map_width: int, map_height: int) -> None:
        """Center the view on the target without leaving the map."""
        self.x = _view_start(target_x, self.width,  map_width)
        self.y = _view_start(target_y, self.height, map_height)
```

The horizontal and the vertical axis follow the same rule, so `_view_start()` has the calculation and `follow()` uses it twice. Take the horizontal axis of a map 120 tiles wide, with a view of 80:

- **In the middle**: with the player at `x = 60`, the view starts at `60 - 40 = 20`, and the player is in the center.
- **Near the left edge**: at `x = 10`, the view would start at `-30`, outside the map. `max(0, ...)` stops it at `0`.
- **Near the right edge**: at `x = 110`, the view would start at `70` and end at `150`. `min(..., map_size - view_size)` stops it at `40`, so that it ends at `120`, where the map ends.

When the view stops at an edge, the player leaves the center and walks to the border.

The camera belongs to the engine. In `game/engine.py`, import it:

```diff
 from game import hud
+from game.camera import Camera
 from game.data import colors, config
```

create it in `Engine.__init__()`:

```diff
         self.mouse_location: tuple[int, int] = (0, 0)
+        self.camera = Camera(config.VIEW_WIDTH, config.VIEW_HEIGHT)
```

and add a method that points it at the player, before `render_hud()`:

```diff
+    def update_camera(self) -> None:
+        self.camera.follow(
+            target_x   = self.player.x,
+            target_y   = self.player.y,
+            map_width  = self.game_map.width,
+            map_height = self.game_map.height,
+        )
+
     def render_hud(self, console: Console) -> None:
```

In `GameState.on_render()`, update the camera first, and then copy only the part that it sees:

```diff
     def on_render(self, console: tcod.console.Console) -> None:
+        self.engine.update_camera()
+        camera = self.engine.camera
+
         world = self.engine.world_console()
         self.on_render_world(world)
-        world.blit(dest=console)
+        world.blit(
+            dest   = console,
+            src_x  = camera.x,
+            src_y  = camera.y,
+            width  = camera.width,
+            height = camera.height,
+        )

         self.engine.render_hud(console)
```

`src_x` and `src_y` say where the rectangle starts on the source console, `world`. `width` and `height` are its size.

The camera is calculated again in every frame, from the position of the player and the size of the map. So there is nothing to update when the player takes the stairs, teleports, or loads a game: the next frame is always right.

Now we can repeat the experiment. Make both sides of the map larger than the view, for every floor. This is only a test; the last step of this part replaces these two lines:

```diff
 # Map generation
-MAP_WIDTH             = 80
-MAP_HEIGHT            = 44
+MAP_WIDTH             = 120
+MAP_HEIGHT            = 66
```

!!! tip "Run it now"
    If you run the game now, you can walk through a dungeon larger than the window. The `@` stays in the center while the map moves under it. Near an edge of the map, the view stops and the `@` walks to the border.

    Look also at what we did not touch. Monsters still hunt you, the field of view still works, and the panel does not move. All of that code works as before because the game still uses map coordinates.

---

## The mouse

One thing is broken. Walk until the view has moved, and put the mouse over a monster: the panel does not show its name. Put the mouse on other tiles, and sometimes a name appears where there is nobody.

The reason is one line from Part 7. The `MouseMotion` case in `GameState.handle_events()` stores the position of the mouse on the *screen*, and everything that reads `mouse_location` uses it as a position on the *map*. They used to be the same numbers.

There is a second problem. The map now has a row 46, and row 46 of the screen is part of the panel. With the mouse over the panel, the game can name a monster that you are not pointing at.

### One place to convert

The mouse gives us a screen position, so we convert it to a map position as soon as it enters the game. The rest of the code never needs to know. Add the conversion to `Camera`, after `follow()`:

```python
    def screen_to_map(self, screen_location: tuple[int, int]) -> tuple[int, int]:
        """Return the map tile drawn at a screen position, or (-1, -1) outside the view."""
        x, y = screen_location
        if 0 <= x < self.width and 0 <= y < self.height:
            return x + self.x, y + self.y

        return -1, -1
```

Outside the view, which here means over the panel, there is no tile to return. `(-1, -1)` is never inside a map, so every `in_bounds()` check that we already have rejects it.

In `Engine.__init__()`, the engine now remembers both positions: the one on the map, which the game uses, and the one on the screen, which we need when the camera moves under a mouse that stays still:

```diff
-        self.mouse_location: tuple[int, int] = (0, 0)
+        self.mouse_location: tuple[int, int] = (0, 0)         # on the map
+        self.mouse_screen_location: tuple[int, int] = (0, 0)  # on the screen
         self.camera = Camera(config.VIEW_WIDTH, config.VIEW_HEIGHT)
```

and one method sets them, before `update_camera()`:

```diff
+    def update_mouse_location(self, screen_location: tuple[int, int]) -> None:
+        self.mouse_screen_location = screen_location
+        self.mouse_location = self.camera.screen_to_map(screen_location)
+
     def update_camera(self) -> None:
```

In `GameState.handle_events()`, the event goes through that method:

```diff
             case tcod.event.MouseMotion():
-                self.engine.mouse_location = event.integer_position
+                self.engine.update_mouse_location(event.integer_position)
                 return self
```

### A mouse that does not move

This is where the screen position matters. The camera can move while the mouse stays still. You take a step, the map moves under the pointer, and the pointer is now over another tile. But the mouse did not move, so no event arrives, and `mouse_location` is out of date.

So we convert the position again each time the camera moves. In `Engine.update_camera()`:

```diff
     def update_camera(self) -> None:
+        old_position = (self.camera.x, self.camera.y)
         self.camera.follow(
             target_x   = self.player.x,
             target_y   = self.player.y,
             map_width  = self.game_map.width,
             map_height = self.game_map.height,
         )
+
+        # The mouse did not move, but it now points at another tile of the map
+        if (self.camera.x, self.camera.y) != old_position:
+            self.update_mouse_location(self.mouse_screen_location)
```

`hud.py` needs no change. `render_names_at_mouse_location()` always worked with map positions, and now it gets one.

!!! tip "Run it now"
    If you run the game now, the name in the panel is the one under the pointer again, anywhere on the map. Over the panel, no name appears.

    Then leave the mouse still over a corpse or an item and take a few steps. The name disappears when the thing is no longer under the pointer. It is a small detail, but a name that belongs to another tile is confusing, so it is worth checking now.

---

## Aiming

The cursor of the spells is drawn on `world`, so it already appears in the right place. Three things about it still need work.

### Clicks

A click also gives a screen position. In `SelectIndexState.event_mousebuttondown()`, convert it with the same method:

```diff
     def event_mousebuttondown(self, event: tcod.event.MouseButtonDown) -> Action | None:
-        x, y = event.integer_position
+        x, y = self.engine.camera.screen_to_map(event.integer_position)
         if self.engine.game_map.in_bounds(x, y) and event.button == 1:
```

### The limits of the cursor

The arrow keys keep the cursor inside the map. That is no longer enough: on a large map, the cursor can leave the view, and the player no longer sees it. It also has to stay inside the view. And if the mouse rests on the panel, the cursor has no tile yet, so it starts from the player. In `SelectIndexState.event_keydown()`:

```diff
+            game_map = self.engine.game_map
+            camera   = self.engine.camera
+
             x, y = self.engine.mouse_location
+            if not game_map.in_bounds(x, y):
+                # The mouse is outside the map: start again from the player
+                x, y = self.engine.player.x, self.engine.player.y
+
             dx, dy = direction
-            x = max(0, min(x + dx * modifier, self.engine.game_map.width - 1))
-            y = max(0, min(y + dy * modifier, self.engine.game_map.height - 1))
+            min_x  = max(0, camera.x)
+            min_y  = max(0, camera.y)
+            max_x  = min(game_map.width,  camera.x + camera.width)  - 1
+            max_y  = min(game_map.height, camera.y + camera.height) - 1
+            x = max(min_x, min(x + dx * modifier, max_x))
+            y = max(min_y, min(y + dy * modifier, max_y))
             self.engine.mouse_location = x, y
```

The limits are the part of the map that is inside the view. Today the view is always inside the map, so the camera alone would be enough. In the next section some maps are smaller than the view, and then the map sets the limit.

The `if` handles a mouse that rests on the panel, where `mouse_location` is `(-1, -1)`. Without it, the first arrow key would send the cursor to a corner of the view.

### The first frame

The game handles all the waiting key presses before it draws again. If a step and the key of a scroll arrive together, the cursor is placed on the player before the camera has followed them. The next frame then moves the camera, converts the mouse position again, and takes the cursor away from the player.

To avoid it, update the camera before placing the cursor, in `SelectIndexState.__init__()`:

```diff
         player = self.engine.player
+        # The player may have moved since the last frame
+        engine.update_camera()
         engine.mouse_location = player.x, player.y
```

!!! note "If you did Part 9 Exercise 3"
    The teleport scroll can send you to any tile you have explored. With these limits, you can only choose a tile that is in the view. Exercise 2 of this part removes the limit.

!!! tip "Run it now"
    If you run the game now and find a scroll that asks for a target, you can check these changes. Hold an arrow key: the cursor stops at the border of the view. Move the mouse over the panel and press an arrow key: the cursor starts again next to you. Click on a monster: the spell goes to that tile.

    Aiming joins the keyboard, the mouse and the camera, so it is worth a minute here before we change the size of the maps again.

---

## Floors that grow

A large map is not better by itself. On floor 1, with six rooms, 120x66 tiles means long corridors with nothing in them. We prefer a dungeon that starts small and grows a little on each floor, so that the player can feel the depth.

We could write a table with nine sizes, like the tables of Part 12a. But these sizes follow a rule, so we write the rule: the size of the first floor, and how much each floor grows. In `game/data/config.py`:

```diff
 # Map generation
-MAP_WIDTH             = 120
-MAP_HEIGHT            = 66
+FIRST_FLOOR_WIDTH     = 60
+FIRST_FLOOR_HEIGHT    = 30
+FLOOR_GROWTH          = 1.1  # each floor is 10% wider and 10% taller
 ROOM_MIN_SIZE         = 7
 ROOM_MAX_SIZE         = 12

 # Final floor
-FINAL_FLOOR       = 10
-BOSS_ROOM_WIDTH   = 24
-BOSS_ROOM_HEIGHT  = 14
+FINAL_FLOOR        = 10
+FINAL_FLOOR_WIDTH  = 80
+FINAL_FLOOR_HEIGHT = 44
+BOSS_ROOM_WIDTH    = 24
+BOSS_ROOM_HEIGHT   = 14
```

The final floor does not follow the rule. It has a single room, so it keeps its old size.

The number of rooms needs new values too:

```diff
 # Limits by floor: (floor_minimum, value), sorted by floor
-MAX_ROOMS_BY_FLOOR    = [(1, 6), (2, 8), (3, 11), (5, 30)]
+MAX_ROOMS_BY_FLOOR    = [(1, 6), (2, 8), (3, 10), (5, 12), (7, 14), (9, 16)]
```

The old maps never reached the limit of 30 rooms: the generator found space for about 15. On the new floor 9 it would find space for about 26, almost all of them with monsters. With the new limits, the number of monsters on each floor stays close to what it was.

### The size of a floor

The formula goes in `game/game_world.py`, as a function before the `GameWorld` class:

```python
def floor_size(floor: int) -> tuple[int, int]:
    """Return the width and height of a floor, in tiles."""
    if floor == config.FINAL_FLOOR:
        return config.FINAL_FLOOR_WIDTH, config.FINAL_FLOOR_HEIGHT

    scale = config.FLOOR_GROWTH ** (floor - 1)
    return round(config.FIRST_FLOOR_WIDTH * scale), round(config.FIRST_FLOOR_HEIGHT * scale)
```

`**` is the power operator. On floor 1 the scale is `1.1 ** 0`, which is `1`. On floor 3 it is `1.1 ** 2`: the first size, multiplied by 1.1 twice. These are the sizes it gives:

| Floor | Map | In the 80x44 view |
| ---: | --- | --- |
| 1 | 60x30 | Space on all sides |
| 2 | 66x33 | Space on all sides |
| 3 | 73x36 | Space on all sides |
| 4 | 80x40 | Fits the width exactly |
| 5 | 88x44 | The view moves left and right |
| 6 | 97x48 | The view moves in every direction |
| 7 | 106x53 | The view moves in every direction |
| 8 | 117x58 | The view moves in every direction |
| 9 | 129x64 | The view moves in every direction |
| 10 | 80x44 | Fits exactly |

Now `GameWorld` does not need to store a size. In `__init__()`, the two parameters go:

```diff
         engine: Engine,
-        map_width: int,
-        map_height: int,
         room_min_size: int,
```

and the two attributes:

```diff
         self.engine                = engine
-        self.map_width             = map_width
-        self.map_height            = map_height
         self.room_min_size         = room_min_size
```

and use the new function in `generate_floor()`:

```diff
     def generate_floor(self) -> None:
         self.current_floor += 1
+        map_width, map_height = floor_size(self.current_floor)
         if self.current_floor == config.FINAL_FLOOR:
             game_map = generate_final_floor(
-                map_width  = self.map_width,
-                map_height = self.map_height,
+                map_width  = map_width,
+                map_height = map_height,
                 player     = self.engine.player,
             )
         else:
             game_map = generate_dungeon(
                 room_min_size = self.room_min_size,
                 room_max_size = self.room_max_size,
-                map_width     = self.map_width,
-                map_height    = self.map_height,
+                map_width     = map_width,
+                map_height    = map_height,
                 player        = self.engine.player,
```

In `game/setup_game.py`, `new_game()` stops passing them:

```diff
         room_max_size = config.ROOM_MAX_SIZE,
-        map_width     = config.MAP_WIDTH,
-        map_height    = config.MAP_HEIGHT,
         seed          = seed,
```

### Maps smaller than the view

The first floors have the opposite problem: the map does not fill the view. We want it in the center, with the same space on both sides.

The camera can do it with a negative position. If the view starts at `-10`, the first 10 columns of the screen are outside the map, and column 10 of the screen shows column 0 of the map. In `game/camera.py`:

```diff
 def _view_start(target: int, view_size: int, map_size: int) -> int:
     """Where the view starts on one axis, with the target in the center."""
+    if map_size < view_size:
+        return (map_size - view_size) // 2  # negative: the map is in the center of the view
+
     return max(0, min(target - view_size // 2, map_size - view_size))
```

On floor 1, that is `(60 - 80) // 2 = -10` for the width. The mouse needs no change: `screen_to_map()` adds the position of the camera, negative or not, and `in_bounds()` rejects the tiles outside the map.

The copy does need one, because a rectangle cannot start at column `-10` of a console. What we copy is the part of the map that is inside the view: on a large map, the whole view; on a small one, the whole map. The camera can calculate it. In `game/camera.py`, after `screen_to_map()`:

```python
    def visible_area(self, map_width: int, map_height: int) -> tuple[slice, slice]:
        """Return the part of the map inside the view, as slices for numpy."""
        x = max(0, self.x)
        y = max(0, self.y)
        return (
            slice(x, min(map_width,  self.x + self.width)),
            slice(y, min(map_height, self.y + self.height)),
        )
```

`slice(a, b)` is the object that Python builds when we write `a:b` inside square brackets. Part 3 used two of them in `RectangularRoom.inner`, one for each axis. A slice keeps its limits in `.start` and `.stop`, and works directly as an index: with `area = (slice(x1, x2), slice(y1, y2))`, `tiles[area]` is the same as `tiles[x1:x2, y1:y2]`.

The `max()` stops the area at the left and top edges of the map, and the `min()` at the right and bottom ones. On floor 1 the camera is at `-10`, but the area starts at `0`.

Now the copy uses it. In `GameState.on_render()`:

```diff
         self.engine.update_camera()
-        camera = self.engine.camera
+        camera   = self.engine.camera
+        game_map = self.engine.game_map
+        area_x, area_y = camera.visible_area(game_map.width, game_map.height)

         world = self.engine.world_console()
         self.on_render_world(world)
         world.blit(
             dest   = console,
-            src_x  = camera.x,
-            src_y  = camera.y,
-            width  = camera.width,
-            height = camera.height,
+            dest_x = area_x.start - camera.x,
+            dest_y = area_y.start - camera.y,
+            src_x  = area_x.start,
+            src_y  = area_y.start,
+            width  = area_x.stop - area_x.start,
+            height = area_y.stop - area_y.start,
         )
```

`dest_x` and `dest_y` say where the copy goes on the screen: where the area starts, minus the position of the camera. On each axis there are two cases:

- **The map is larger than the view**: the area starts at the camera, so the copy goes to `0` on the screen.
- **The map is smaller**: the area starts at `0`, so the copy goes to `-camera.x`, and the map is in the center of the view.

### Only the tiles that we see

The area is useful for one more thing. `GameMap.render()` still calculates the colors of every tile of the map, and the copy uses only the ones inside the view. On floor 9 that is 8,256 tiles to show 3,520, and the larger the map, the bigger the waste. So it calculates only the area. In `game/map/game_map.py`:

```diff
-    def render(self, console: Console) -> None:
-        console.rgb[0 : self.width, 0 : self.height] = np.select(
-            condlist   = [self.visible, self.explored],
-            choicelist = [self.tiles["in_fov"], self.tiles["out_of_fov"]],
+    def render(self, console: Console, area: tuple[slice, slice]) -> None:
+        console.rgb[area] = np.select(
+            condlist   = [self.visible[area], self.explored[area]],
+            choicelist = [self.tiles["in_fov"][area], self.tiles["out_of_fov"][area]],
             default    = tile_types.UNSEEN,
         )
```

Every array is cut with the same `[area]`, so they all have the same shape, and the result goes to the same place on `world`. `GameMap` receives two slices, not the camera, so it still knows nothing about cameras.

`world` still needs no clearing. Outside the area, a cell can keep something from an earlier frame, such as a monster that was drawn there, but the copy never takes it. Inside the area, every cell is written again before anything is drawn on it.

The entities do not change. The ones outside the view are still drawn on `world`, and the copy leaves them out. There are only a few of them.

`GameState.on_render_world()` gives it the area:

```diff
     def on_render_world(self, world: tcod.console.Console) -> None:
         """Draw what is on the map, in map coordinates."""
-        self.engine.game_map.render(world)
+        game_map = self.engine.game_map
+        area     = self.engine.camera.visible_area(game_map.width, game_map.height)
+        game_map.render(world, area)
```

The states that add their own drawing, like the targeting cursor, do not change: they still call `super().on_render_world(world)`.

![Floor 1, a small map in the center of the view](images/part_12d_small_floor.png)

!!! tip "Run it now"
    If you run the game now, floor 1 is a small map in the center of the view. Go down, and each floor takes a little more space. On floor 5 the view starts to move.

    Floor 5 is far away for a quick check. To see a large floor at once, set `FIRST_FLOOR_WIDTH = 120` and `FIRST_FLOOR_HEIGHT = 60` and start a new game. Seeing both cases now is useful, because each one uses a different half of the copy.

---

## Testing your work

Run the game with `uv run main.py` (or `python main.py`). Use the real sizes for the first three checks, and `FIRST_FLOOR_WIDTH = 120` with `FIRST_FLOOR_HEIGHT = 60` for the rest:

- [ ] Floor 1 appears in the center of the view, and floor 2 is a little larger
- [ ] On floor 1, the mouse names the monster under the pointer, and nothing outside the map
- [ ] On floor 1, the targeting cursor cannot leave the map
- [ ] On a large floor, the `@` stays in the center, and walks to the border near each edge of the map
- [ ] The panel and the menus do not move
- [ ] With the mouse still, the name in the panel changes as you walk
- [ ] Over the panel, the mouse shows no name
- [ ] While aiming, the cursor stops at the border of the view, and a click goes to the tile under the pointer
- [ ] After taking the stairs, down and back up, the view is right from the first frame
- [ ] Saving, quitting and continuing on a large floor shows the same view

When it all works, set `FIRST_FLOOR_WIDTH = 60` and `FIRST_FLOOR_HEIGHT = 30` again.

---

## Summary

The dungeon no longer depends on the size of the window. Key additions:

- **Map and screen coordinates** are now two different things: the game uses the first, the window uses the second
- **A console for the world**, as large as the map: the engine keeps it between frames and leaves it out of the save file with `__getstate__()`; `on_render_world()` draws on it, `blit()` copies the visible part, and `Engine.render_hud()` draws the panel
- **`HUD_HEIGHT` and `HUD_Y`**: the rows of the panel in one place, and an `assert` that the view and the panel fit on the screen
- **`Camera`**: follows the player, stops at the edges of the map, and centers the maps that are smaller than the view
- **`Camera.visible_area()`**: the part of the map inside the view, as two slices; the copy uses it, and `GameMap.render()` calculates only those tiles
- **`Camera.screen_to_map()`**: the only place that converts a position, for the mouse and the clicks
- **`Engine.update_camera()`**: called in every frame; it also converts the mouse position again when the view moves
- **`floor_size()`**: the size of each floor, from a first size and a growth of 10%

And one rule for everything you draw from now on: what is in the world is drawn on the world; what is on the screen is drawn on the screen.

**Local Class Diagram**:

![classes](images/classes/part12d_local_classes.png)

**File structure**:

```text
main.py
game/
├── __init__.py
├── actions.py
├── camera.py                   ← new
├── engine.py                   ← modified
├── exceptions.py
├── game_world.py               ← modified
├── hud.py                      ← modified
├── game_states.py              ← modified
├── message_log.py
├── morgue.py
├── run_stats.py
├── setup_game.py               ← modified
├── data/
│   ├── __init__.py
│   ├── colors.py
│   ├── config.py               ← modified
│   ├── keys.py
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
│       ├── inventory.py
│       └── level.py
└── map/
    ├── __init__.py
    ├── game_map.py             ← modified
    ├── tile_types.py
    └── map_generator.py
```

---

## Exercises

The next parts assume you did these exercises. Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in, and when a later part builds on an exercise, it points out the code that comes from it.

1. **Scroll margins**:

    The map now moves with every step, which can tire the eyes. Many games move the view only when the player comes near its border: in the middle of the screen, the `@` walks and the map stays still.

    Add a margin of 10 tiles on each side of the view. The camera should move only when the player enters it. The change fits in `game/camera.py` and one new constant.

    Why 10, and not 3? Think about what the player can see.

    ??? note "Reference implementation"
        The margin goes in `game/data/config.py`:

        ```diff
             "the view and the HUD panel must fit on the screen"
         )

        +# Part-12d. Exercise 1: Scroll margins
        +SCROLL_MARGIN = 10  # at least FOV_RADIUS, so that everything the player sees is on screen
        +
         # Map generation
        ```

        With a margin of 3, the player could stand 3 tiles from the border, and a monster that they can see would be outside the screen. If you changed `FOV_RADIUS` in Part 4 Exercise 1, use a margin at least as large.

        In `game/camera.py`, import the configuration:

        ```diff
         from __future__ import annotations

        +from game.data import config  # Part-12d. Exercise 1: Scroll margins
        +

         def _view_start(target: int, view_size: int, map_size: int) -> int:
        ```

        The new position now depends on the old one, so `_view_start()` receives it:

        ```diff
        -def _view_start(target: int, view_size: int, map_size: int) -> int:
        -    """Where the view starts on one axis, with the target in the center."""
        +# Part-12d. Exercise 1: Scroll margins
        +def _view_start(old_start: int, target: int, view_size: int, map_size: int) -> int:
        +    """Where the view starts on one axis. It moves only if the target enters a margin."""
             if map_size < view_size:
                 return (map_size - view_size) // 2  # negative: the map is in the center of the view

        -    return max(0, min(target - view_size // 2, map_size - view_size))
        +    # With a margin over half the view, the two limits below would contradict each other
        +    margin = min(config.SCROLL_MARGIN, (view_size - 1) // 2)
        +    start  = min(old_start, target - margin)
        +    start  = max(start, target + margin + 1 - view_size)
        +    return max(0, min(start, map_size - view_size))
        ```

        and `follow()` passes it:

        ```diff
        -        """Center the view on the target without leaving the map."""
        -        self.x = _view_start(target_x, self.width,  map_width)
        -        self.y = _view_start(target_y, self.height, map_height)
        +        """Keep the target inside the margins without leaving the map."""
        +        self.x = _view_start(self.x, target_x, self.width,  map_width)
        +        self.y = _view_start(self.y, target_y, self.height, map_height)
        ```

        On the horizontal axis, the `min()` moves the view when the player enters the left margin, and the `max()` when they enter the right one. In between, `start` is still `old_start`, and the view does not move.

        The last line is the same limit as before, and it must always run: after the stairs, the old position may be outside the new map.

        The camera now has a memory: where the view is depends on the path the player took, not only on where they stand. `x` and `y` are saved with the engine, like everything else, so after loading a game you see the same view as before.

    !!! info "Cameras in side-scrolling games"
        Platform games spent years on this problem. Super Mario Bros. only scrolls forward. Later games added dead zones like our margins, views that look ahead of the player, and vertical scrolling that waits until the player lands.

        Itay Keren's GDC talk [*Scroll Back: The Theory and Practice of Cameras in Side-Scrollers*](https://www.gamedeveloper.com/design/scroll-back-the-theory-and-practice-of-cameras-in-side-scrollers) shows many of these techniques, with animations.

2. **Look mode**:

    A floor can now be larger than the screen, so the player cannot see all of it at once, not even after reading a mapping scroll (Part 9 Exercise 1). Add a command, on the `X` key, that moves a cursor over the whole map without moving the player and without using a turn. When the cursor comes to the border, the view follows it. `Esc` returns to the player.

    `SelectIndexState` already does most of the work. Change it so that the view follows the cursor, and the teleport scroll can also reach the whole map again.

    Be careful with the mouse. `Engine.update_camera()` does two things, and while the cursor moves with the keyboard, you want neither of them.

    ??? note "Reference implementation"
        The command goes in `game/data/keys.py`, in the help and in the names for the key file (Part 10d):

        ```diff
         STAIRS    = Command([tcod.event.KeySym.RETURN, tcod.event.KeySym.KP_ENTER], "Take the stairs")
        +LOOK      = Command([tcod.event.KeySym.X],      "Look around")  # Part-12d. Exercise 2: Look mode
         HELP      = Command([tcod.event.KeySym.F1],     "Show this help")
        ```

        ```diff
        -    "Actions":     [PICKUP, INVENTORY, DROP, STAIRS, HELP, MAIN_MENU],
        +    "Actions":     [PICKUP, INVENTORY, DROP, STAIRS, LOOK, HELP, MAIN_MENU],  # Part-12d. Exercise 2: Look mode
        ```

        ```diff
             "stairs":          STAIRS,
        +    "look":            LOOK,  # Part-12d. Exercise 2: Look mode
             "help":            HELP,
        ```

        In `game/game_states.py`, `GameState` gets a method that decides what the camera follows, so that a state can change it:

        ```diff
             def on_render(self, console: tcod.console.Console) -> None:
        -        self.engine.update_camera()
        +        self.update_camera()  # Part-12d. Exercise 2: Look mode
                 camera   = self.engine.camera
        ```

        ```diff
        +    # Part-12d. Exercise 2: Look mode
        +    def update_camera(self) -> None:
        +        self.engine.update_camera()
        +
             def on_render_world(self, world: tcod.console.Console) -> None:
                 """Draw what is on the map, in map coordinates."""
        ```

        `SelectIndexState` replaces it with a method that does nothing. Otherwise, each frame would bring the view back to the player:

        ```diff
                 engine.update_camera()
                 engine.mouse_location = player.x, player.y

        +    # Part-12d. Exercise 2: Look mode
        +    def update_camera(self) -> None:
        +        """Do nothing: here the view follows the cursor, not the player."""
        +
             def on_render_world(self, world: tcod.console.Console) -> None:
        ```

        In `event_keydown()`, the whole map is the limit again, and the camera follows the cursor:

        ```diff
                     game_map = self.engine.game_map
        -            camera   = self.engine.camera

                     x, y = self.engine.mouse_location
        ```

        ```diff
                     dx, dy = direction
        -            min_x  = max(0, camera.x)
        -            min_y  = max(0, camera.y)
        -            max_x  = min(game_map.width,  camera.x + camera.width)  - 1
        -            max_y  = min(game_map.height, camera.y + camera.height) - 1
        -            x = max(min_x, min(x + dx * modifier, max_x))
        -            y = max(min_y, min(y + dy * modifier, max_y))
        +            # Part-12d. Exercise 2: Look mode
        +            x = max(0, min(x + dx * modifier, game_map.width  - 1))
        +            y = max(0, min(y + dy * modifier, game_map.height - 1))
                     self.engine.mouse_location = x, y
        +            self.engine.camera.follow(x, y, game_map.width, game_map.height)
        ```

        We call `camera.follow()` and not `engine.update_camera()`, which would follow the player, and could also convert the mouse position again and send the cursor back to the pointer.

        The new state only has to ignore the selection. Add it after `SelectIndexState`:

        ```python
        # Part-12d. Exercise 2: Look mode
        class LookState(SelectIndexState):
            """Moves the view over the map while the player stays in place."""

            def on_index_selected(self, x: int, y: int) -> Action | None:
                return None
        ```

        And `MainGameState.event_keydown()` opens it:

        ```diff
                 if key in keys.STAIRS:
                     return TakeStairsAction()

        +        # Part-12d. Exercise 2: Look mode
        +        if key in keys.LOOK:
        +            return LookState(self.engine)
        +
        ```

        The panel names what is under the cursor, because the cursor *is* `mouse_location`. `Esc` goes back to `MainGameState`, and its first frame follows the player again. With the margins of Exercise 1, the view moves back only as far as it needs to, so the player may appear near a border and not in the center.
