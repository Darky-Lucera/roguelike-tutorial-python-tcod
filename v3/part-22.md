# Part 22: A Window of Any Size

Since Part 1, the player can resize the window, but the game always shows 80x50 tiles. A larger window only makes the tiles larger. In this part, a larger window shows more of the dungeon, and the player chooses the size of the tiles with the keyboard.

---

## What You Will Build

By the end of this part, the game opens in a window that fits your monitor. Drag a border or maximize the window, and more of the map appears around the player; the tiles keep their size. `Ctrl` and `+` make the tiles larger, `Ctrl` and `-` make them smaller. The panel always stays at the bottom of the window, and the main menu stays in the center.

![Floor 6 in a large window: the whole floor fits, with the panel at the bottom](images/part_22_wide_window.png)

The picture is scaled to fit the page, so its tiles look smaller than in the pictures of earlier parts. In the game, the tiles keep their size, and the window shows more of them.

## Learning goals

In this part we will:

- Create a console with as many tiles as fit in the window, and create it again when the window changes size
- Draw the panel and the view from the size of the console, not from fixed numbers
- Keep the main menu in the center of a large screen
- Let the player choose the zoom with `Ctrl` and `+` or `-`
- Open the window at a size that suits the monitor

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [A console as large as the window](#a-console-as-large-as-the-window). You can come back here at any time, even after you finish the tutorial.

### Larger tiles or more tiles

Part 1 made the window resizable. Since then, `context.present()` takes our console of 80x50 tiles and stretches it to fill the window. A window twice as wide shows the same 80 columns, each one twice as wide. A window with a different shape stretches the tiles in one direction only, so they are no longer square.

There is another option: keep the tiles at the same size, and give the console more of them. A larger window then shows more of the map. That is what we build here. It works because of Part 21: the camera already shows only the part of the map that fits in the view, so a larger view simply shows a larger part.

### Two numbers: zoom and size

Our tiles are 12x12 pixels in the font file. The **zoom** says how many pixels of the screen each pixel of the font takes. At zoom 1.5, a tile takes 18x18 pixels of the screen.

The number of tiles then follows from the size of the window. A window of 1920x1080 pixels at zoom 1.5 fits 1920 / 18 = 106 columns and 1080 / 18 = 60 rows.

So the two numbers have different owners:

- **The zoom belongs to the player.** It depends on the eyes of the player and the size of the monitor, so the player chooses it.
- **The size belongs to the window.** With the zoom fixed, the console gets as many tiles as fit, and never fewer than 80x50, because our menus and panel need that much space.

When the window is too small for 80x50 tiles at the zoom the player chose, the game uses a smaller zoom for as long as the window stays small. The choice of the player is not lost: when the window grows again, the game returns to it.

!!! info "Why not only whole numbers?"
    Many games that use pixel art allow only whole zooms: 1, 2, 3. Each pixel of the font then becomes a square of 1, 4 or 9 pixels on the screen, and the tiles stay sharp.

    For us, the steps between whole numbers are too large. 80x50 tiles at zoom 2 need 1920x1200 pixels, more than a common laptop screen has. With only whole numbers, that laptop would get zoom 1 and tiles of 12 pixels, which are hard to read. With steps of 0.25, it gets zoom 1.5.

    A tile at zoom 1.5 does not fit exactly on the pixels of the screen, so the scaling has to blend pixels. That is why Part 1 chose linear sampling: the text looks a little softer, but every tile looks the same.

---

## A console as large as the window

!!! info "Where you stand"
    This part starts from the end of Part 21. Two listings change code next to lines from the Part 21 exercises; a note after each one says what to keep. The `...` in the listing of `render_hud()` hide arguments that do not change, including the ones from earlier exercises.

Today `main()` creates one console of 80x50 tiles and passes it to `run()`. The size of the console now depends on the window, so `run()` creates it, and creates it again when the window changes size.

The context can calculate the size for us. `context.new_console()` returns a console with as many tiles as fit in the window at a given zoom, which tcod calls `magnification`. In `main.py`, add this function before `run()`:

```python
def new_console(context: tcod.context.Context, zoom: float) -> tcod.console.Console:
    """Return a console with as many tiles as fit in the window at this zoom."""
    return context.new_console(
        min_columns   = config.SCREEN_WIDTH,
        min_rows      = config.SCREEN_HEIGHT,
        magnification = zoom,
        order         = "F",
    )
```

`min_columns` and `min_rows` set the smallest size. In a small window, the console still has 80x50 tiles, and `present()` makes them smaller to fit. `order="F"` is the same as in Part 1: we index the console as `[x, y]`.

`SCREEN_WIDTH` and `SCREEN_HEIGHT` now have a slightly different meaning. Say so in `game/data/config.py`:

```diff
 # Screen / window
-SCREEN_WIDTH  = 80
+SCREEN_WIDTH  = 80  # the smallest console: a larger window shows more tiles
 SCREEN_HEIGHT = 50
```

In `run()`, the console is no longer a parameter. It is created before the loop, and again when the window changes size:

```diff
 def run(
     state: BaseGameState,
     context: tcod.context.Context,
-    console: tcod.console.Console,
     on_exit: Callable[[BaseGameState], None] | None = None,
 ) -> None:
     """Drive the game state machine until SystemExit. Calls on_exit(state) before re-raising."""
+    zoom    = 1.0
+    console = new_console(context, zoom)
     try:
         while True:
             console.clear()
             state.on_render(console = console)
             context.present(console)

             for event in tcod.event.wait():
                 event = context.convert_event(event)
+                if isinstance(event, tcod.event.WindowResized):
+                    console = new_console(context, zoom)
+                    continue
+
                 state = state.handle_events(event)
```

`WindowResized` arrives each time the size of the window changes: when the player drags a border, maximizes the window, or restores it. `continue` skips the state: the size of the console is a matter for the loop, not for the game. The next frame draws on the new console.

!!! info "Which events tell us about the size?"
    SDL sends several window events for one change. Maximizing a window, for example, sends `WindowMaximized`, `WindowMoved`, `WindowResized` and `PixelSizeChanged`. `WindowResized` is in every group that changes the size, so it is the only one we need.

    Moving the window to another monitor sends no `WindowResized`. The window keeps its size in pixels, even if the other monitor uses another scale in the system settings, so the console can stay as it is.

Finally, `main()` no longer creates a console:

```diff
     ) as context:
-        console = tcod.console.Console(config.SCREEN_WIDTH, config.SCREEN_HEIGHT, order="F")
-        run(state, context, console, on_exit=save_game)
+        run(state, context, on_exit=save_game)
```

!!! tip "Run it now"
    If you run the game now, it looks the same as before: the window opens with 80x50 tiles of 12 pixels. Now maximize it.

    The main menu stays in the top-left corner. Start a game: the map still uses only 80 columns, the panel floats in the middle of the screen, and `Turns` and the help hint are at the new bottom. Every one of these comes from a number that assumes a screen of 80x50. The next sections remove them, one by one.

---

## The panel at the bottom

Since Part 8, the rows of the panel come from `HUD_Y`, the first row of the panel. In Part 13, `config.py` calculates it from `SCREEN_HEIGHT`. That was right while the console always had 50 rows. Now the first row of the panel depends on the console.

The functions in `game/hud.py` use `HUD_Y` as the default value of their `y` parameter. A default that is wrong on most screens is a trap: any call that forgets `y` draws in the middle of the screen. So `y` loses its default, and each call must give it. In `render_panel()`:

```diff
 def render_panel(
     console: Console,
-    y: int      = config.HUD_Y,
+    y: int,
     height: int = config.HUD_HEIGHT,
 ) -> None:
```

A parameter without a default cannot come after one with a default, so in the next three functions `y` moves up, before `total_width`. In `render_bar()`:

```diff
     maximum_value: float,
+    y: int,
     total_width: int = config.BAR_WIDTH,
-    y: int           = config.HUD_Y + 1,
 ) -> None:
```

In `render_xp_bar()`:

```diff
+    y: int,
     total_width: int      = config.BAR_WIDTH,
-    y: int                = config.HUD_Y + 2,
 ) -> None:
```

In `render_gold()`:

```diff
     gold: int,
+    y: int,
     total_width: int = config.BAR_WIDTH,
-    y: int           = config.HUD_Y,
 ) -> None:
```

And in `render_dungeon_level()`:

```diff
     dungeon_floor: int,
-    y: int = config.HUD_Y,
+    y: int,
 ) -> None:
```

All the calls are in `Engine.render_hud()`, in `game/engine.py`. The method calculates the first row of the panel once, from the console it receives, and passes it to every piece:

```diff
     def render_hud(self, console: Console) -> None:
-        hud.render_panel(console=console)
+        hud_y = console.height - config.HUD_HEIGHT
+        hud.render_panel(console=console, y=hud_y)

         MessageLog.render(
             console = console,
             x       = config.BAR_WIDTH + 1,
-            y       = config.HUD_Y + 1,
+            y       = hud_y + 1,
             width   = 40,
             height  = config.HUD_HEIGHT - 1,
         )

         hud.render_bar(
             console       = console,
+            y             = hud_y + 1,
             current_value = self.player.fighter.hp,
             ...
         )

         hud.render_xp_bar(
             console          = console,
+            y                = hud_y + 2,
             current_xp       = self.player.level.current_xp,
             ...
         )

         hud.render_gold(
             console = console,
+            y       = hud_y,
             gold    = self.player.inventory.gold,
         )

         hud.render_dungeon_level(
             console       = console,
+            y             = hud_y,
             dungeon_floor = self.game_world.current_floor,
         )

         hud.render_names_at_mouse_location(
             console        = console,
             x              = config.BAR_WIDTH + 1,
-            y              = config.HUD_Y,
+            y              = hud_y,
             mouse_location = self.mouse_location,
```

The `Turns` counter of Part 1 Exercise 3 and the help hint of Part 15 already use `console.height - 1`, so they need no change.

Now nothing reads `HUD_Y`. Remove it from `game/data/config.py`:

```diff
 # HUD layout
 HUD_HEIGHT     = 6
-HUD_Y          = SCREEN_HEIGHT - HUD_HEIGHT  # the first row of the panel
 BAR_WIDTH      = 24
```

---

## The view fills the screen

The camera of Part 21 has the size `VIEW_WIDTH` x `VIEW_HEIGHT`, which `config.py` calculates from the screen of 80x50. Now the view is the whole console above the panel, and the console can change size between two frames. So `GameState.on_render()` gives the camera its size at the start of every frame. In `game/game_states.py`:

```diff
     def on_render(self, console: tcod.console.Console) -> None:
+        camera        = self.engine.camera
+        camera.width  = console.width
+        camera.height = console.height - config.HUD_HEIGHT
         self.engine.update_camera()
-        camera   = self.engine.camera
         game_map = self.engine.game_map
```

If you did Exercise 2 of Part 21, the line after the new block is `self.update_camera()`. Keep it as it is.

The camera gets its size before `update_camera()`, so `follow()` centers the player in the new view, and small maps are centered in it.

### A pointer over another tile

When the window or the zoom changes, every tile moves to another place on the screen. The pointer has not moved, so no event arrives, and `mouse_location` still names the tile that *was* under the pointer.

Part 21 had the same problem when the camera moved, and converted the screen position again. That does not work here: the screen position itself is out of date, because it was measured on the old console.

The number of tiles does not tell us either. A window that gets a little smaller can keep its 80x50 tiles, only smaller, and the same pixel is then over another tile. What always changes is the console itself: `run()` creates a new one for every new size and every new zoom.

So `GameState` remembers the console of the last frame, and when a different one arrives, it forgets the position of the mouse. The game creates a new state each time a menu opens or closes, and every one of them draws the map, so the memory goes in a class variable, as in the `MessageLog` of Part 8. In `game/game_states.py`, import `ClassVar`:

```diff
 import textwrap
-from typing import TYPE_CHECKING
+from typing import TYPE_CHECKING, ClassVar
```

add the variable to `GameState`:

```diff
 class GameState(BaseGameState):
+    # Shared by every game state, and not saved: pickle keeps only instance attributes
+    last_console: ClassVar[tcod.console.Console | None] = None

     def __init__(self, engine: Engine) -> None:
```

and check it at the start of `on_render()`:

```diff
     def on_render(self, console: tcod.console.Console) -> None:
+        if console is not GameState.last_console:
+            # A new size or zoom puts another tile under the pointer: ignore it until the mouse moves
+            GameState.last_console = console
+            self.engine.update_mouse_location((-1, -1))
+
         camera        = self.engine.camera
```

`is not` compares objects, not their contents: two consoles of 80x50 are still two different consoles. We write `GameState.last_console`, not `self.last_console`, because an assignment through `self` would create an attribute on that one state, and pickle would save it.

`(-1, -1)` is outside the view, so the panel shows no name, and the targeting cursor starts again from the player. The next movement of the mouse brings a new, correct position. A popup also works: it draws the state behind it first, so that state sees the new console.

The engine creates the camera before there is any console. In `Engine.__init__()`, it starts with no size:

```diff
         self.mouse_screen_location: tuple[int, int] = (0, 0)  # on the screen
-        self.camera = Camera(config.VIEW_WIDTH, config.VIEW_HEIGHT)
+        self.camera = Camera(0, 0)  # GameState.on_render() gives it the size of the view
```

The first frame gives it one. A game saved in Part 21 still loads: its camera has the old size, and the first frame replaces it.

The view constants and the `assert` of Part 21 have nothing left to check. `new_console()` never returns fewer than 80x50 tiles, so the view and the panel always fit. In `game/data/config.py`, remove them:

```diff
 XP_LEVEL_WIDTH = 4  # Part-17. Exercise 1: XP display

-# Camera: the part of the screen that shows the map
-VIEW_WIDTH  = SCREEN_WIDTH
-VIEW_HEIGHT = SCREEN_HEIGHT - HUD_HEIGHT
-
-assert VIEW_WIDTH <= SCREEN_WIDTH and VIEW_HEIGHT + HUD_HEIGHT <= SCREEN_HEIGHT, (
-    "the view and the HUD panel must fit on the screen"
-)
-
```

If you did Exercise 1 of Part 21, `SCROLL_MARGIN` comes next. It stays.

!!! tip "Run it now"
    If you run the game now and maximize the window, the map uses the whole screen above the panel, and the panel is at the bottom. Floor 1 is in the center, with more black space around it. On the deeper floors, the view moves later than before, because more of the map fits.

    Then open the inventory and aim a scroll on the large screen. Windows and cursors are drawn on the console, wherever its edges are now, so this is a good moment to check them.

---

## The main menu in the center

The main menu still draws its picture at `(0, 0)`, and its picture is exactly 80x50 tiles. On a larger console it sits in the top-left corner, and the box of the options, which is centered on the whole console, no longer sits on the picture.

We solve it with the tool of Part 21: draw on a console of a fixed size, and copy it with `blit()`. In `MainMenuState`, the old `on_render()` becomes `_render_menu()`, and the new `on_render()` gives it a console of 80x50 tiles:

```diff
     def on_render(self, console: tcod.console.Console) -> None:
+        menu = tcod.console.Console(config.SCREEN_WIDTH, config.SCREEN_HEIGHT, order="F")
+        self._render_menu(menu)
+        menu.blit(
+            dest   = console,
+            dest_x = (console.width  - menu.width)  // 2,
+            dest_y = (console.height - menu.height) // 2,
+        )
+
+    def _render_menu(self, console: tcod.console.Console) -> None:
         # Draw the main menu background image
         console.draw_semigraphics(self._bg, 0, 0)
```

The rest of the method does not change. It still draws on a console called `console`, which is now always 80x50, so its positions are right again. The menu is centered on the screen, with black space around it.

Part 21 kept the console of the world between frames because it can be large. This one is small, and the menu draws a frame only when an event arrives, so creating it in each frame costs nothing that we could notice.

---

## Zoom

The console follows the window, but the zoom is still fixed at 1.0. Now the player chooses it.

First, the size of a step and the smallest zoom. In `game/data/config.py`:

```diff
 APP_ID        = "com.tutorial.roguelike"
+ZOOM_STEP     = 0.25
+ZOOM_MIN      = 0.75
```

At zoom 0.75, a tile takes 9x9 pixels. That is small, but it can still be read, and 80x50 tiles fit in 720x450 pixels, so the window fits even a small screen. Below that, the tiles are too small to read.

The keys are the same as in web browsers: `Ctrl` and `+` to zoom in, `Ctrl` and `-` to zoom out. In `game/data/keys.py`, after the cursor modifiers:

```diff
 CURSOR_FASTER = tcod.event.Modifier.LCTRL  | tcod.event.Modifier.RCTRL   # x10
+
+# Window zoom: Ctrl and one of these keys, on every screen
+ZOOM_MODIFIER = tcod.event.Modifier.LCTRL | tcod.event.Modifier.RCTRL
+ZOOM_IN  = (tcod.event.KeySym.PLUS, tcod.event.KeySym.EQUALS, tcod.event.KeySym.KP_PLUS)
+ZOOM_OUT = (tcod.event.KeySym.MINUS, tcod.event.KeySym.KP_MINUS)
```

On a US keyboard, `+` is `Shift` and `=`, so `ZOOM_IN` also accepts `=`. `KP_PLUS` and `KP_MINUS` are the keys of the numeric keypad.

These are plain tuples of keys, not `Command` objects, because the label of a `Command` cannot show that `Ctrl` is needed. The help screen should still show them, so they get their own rows, like the cursor modifiers. After `TARGETING_MODIFIERS`:

```python
WINDOW_HELP = [
    ("[ Ctrl ] + [ + ]", "Zoom in"),
    ("[ Ctrl ] + [ - ]", "Zoom out"),
]
```

and in `_help_text()`, in `game/game_states.py`, a section at the end:

```diff
     rows.extend(keys.TARGETING_MODIFIERS)
+    rows.append(("", ""))
+
+    rows.append(("Window", ""))
+    rows.extend(keys.WINDOW_HELP)
```

### The largest zoom that fits

A zoom is only useful if 80x50 tiles still fit in the window. In `main.py`, import `math`, and `keys` for the zoom keys:

```diff
 import logging
+import math
 from collections.abc import Callable
```

```diff
-from game.data import config
+from game.data import config, keys
```

and add two functions after `new_console()`:

```python
def fit_zoom(width: int, height: int, tileset: tcod.tileset.Tileset) -> float:
    """Return the largest zoom step that fits the smallest console in this many pixels."""
    fit = min(
        width  / (tileset.tile_width  * config.SCREEN_WIDTH),
        height / (tileset.tile_height * config.SCREEN_HEIGHT),
    )
    return max(config.ZOOM_MIN, math.floor(fit / config.ZOOM_STEP) * config.ZOOM_STEP)


def max_zoom(context: tcod.context.Context, tileset: tcod.tileset.Tileset) -> float:
    """Return the largest zoom step that fits the smallest console in the window."""
    renderer = context.sdl_renderer
    assert renderer is not None
    width, height = renderer.output_size
    return fit_zoom(width, height, tileset)
```

`fit_zoom()` divides the space by the size of 80x50 tiles at zoom 1. In a window of 1920x1000 pixels, that is `min(1920 / 960, 1000 / 600) = 1.67`. Then it rounds down to a whole number of steps: `math.floor(1.67 / 0.25)` is `6`, and `6 * 0.25` is `1.5`. In a very small window, `max()` keeps the zoom at 0.75.

`max_zoom()` measures the window. `renderer.output_size` is its size in real pixels, the same pixels the console is drawn on. The `assert` is there for the type checkers: `sdl_renderer` can return `None` in general, but our context always has a renderer.

### A zoom key

One more function, after `max_zoom()`, turns a key press into a change of zoom:

```python
def zoom_change(event: tcod.event.Event) -> float:
    """Return how much a key press changes the zoom: one step up, one step down, or nothing."""
    if not isinstance(event, tcod.event.KeyDown) or not event.mod & keys.ZOOM_MODIFIER:
        return 0.0

    if event.sym in keys.ZOOM_IN:
        return config.ZOOM_STEP

    if event.sym in keys.ZOOM_OUT:
        return -config.ZOOM_STEP

    return 0.0
```

### The loop keeps two zooms

`run()` now needs the tileset, to know the size of a tile. It keeps two zooms, as the Background explains: `preferred_zoom`, the choice of the player, and `zoom`, the one in use:

```diff
 def run(
     state: BaseGameState,
     context: tcod.context.Context,
+    tileset: tcod.tileset.Tileset,
     on_exit: Callable[[BaseGameState], None] | None = None,
 ) -> None:
     """Drive the game state machine until SystemExit. Calls on_exit(state) before re-raising."""
-    zoom    = 1.0
-    console = new_console(context, zoom)
+    preferred_zoom = 1.0
+    zoom           = min(preferred_zoom, max_zoom(context, tileset))
+    console        = new_console(context, zoom)
     try:
         while True:
             console.clear()
             state.on_render(console = console)
             context.present(console)

             for event in tcod.event.wait():
                 event = context.convert_event(event)
                 if isinstance(event, tcod.event.WindowResized):
-                    console = new_console(context, zoom)
+                    zoom    = min(preferred_zoom, max_zoom(context, tileset))
+                    console = new_console(context, zoom)
                     continue

+                change = zoom_change(event)
+                if change:
+                    preferred_zoom = max(config.ZOOM_MIN, min(zoom + change, max_zoom(context, tileset)))
+                    zoom           = preferred_zoom
+                    console        = new_console(context, zoom)
+                    continue
+
                 state = state.handle_events(event)
```

The two cases follow the two rules:

- **The window changes size**: the zoom in use is the choice of the player, unless the window is too small for it. When the window grows again, `min()` returns `preferred_zoom` again.
- **The player presses a zoom key**: the step starts from the zoom on the screen, not from the preference. If the window had already lowered the zoom to 1.5, `Ctrl` and `-` go to 1.25, which is what the player sees as one step. The result becomes the new preference, and it stays between `ZOOM_MIN` and the largest zoom that fits.

The zoom keys also skip the state with `continue`. They work on every screen, the main menu included, and no state ever sees them.

In `main()`, pass the tileset:

```diff
     ) as context:
-        run(state, context, on_exit=save_game)
+        run(state, context, tileset, on_exit=save_game)
```

!!! tip "Run it now"
    If you run the game now, the menu is in the center of the window even when you maximize it. Maximize the window and press `Ctrl` and `+` a few times: the tiles grow, and at some point they stop, because 80x50 of them would no longer fit. `Ctrl` and `-` bring you back to more, smaller tiles.

    Now choose a large zoom and make the window smaller: the tiles get smaller with it. Make it large again, and your zoom comes back. Press `F1` to see the new keys at the end of the help.

    Finally, start a game, put the mouse over a monster, and change the zoom with the keyboard without touching the mouse. The name disappears from the panel; move the mouse, and the right name comes back.

---

## A window that fits the monitor

One thing is left. The window still opens at 960x600 pixels, the size of 80x50 tiles at zoom 1. On a large monitor that is a small window with small tiles. The game should open with the largest zoom that fits the monitor, in a window of exactly 80x50 tiles, in the center of the screen.

tcod has no function that tells us the free space on the monitor, but SDL has, and Part 1 already called SDL directly with `tcod.lib.SDL_SetHint()`. In `main.py`, after `zoom_change()`:

```python
def usable_area(window: tcod.sdl.video.Window) -> tuple[int, int, int, int]:
    """Return x, y, width and height of the monitor area where the inside of the window fits."""
    display = tcod.lib.SDL_GetDisplayForWindow(window.p)
    area    = tcod.ffi.new("SDL_Rect *")
    tcod.lib.SDL_GetDisplayUsableBounds(display, area)

    # The title bar is outside the window size, but it also needs room on the monitor
    title_bar = window.border_size[0]
    return area.x, area.y + title_bar, area.w, area.h - title_bar
```

`SDL_GetDisplayForWindow()` returns the monitor the window is on, and `SDL_GetDisplayUsableBounds()` the part of that monitor that windows can use: the whole screen minus the taskbar or the menu bar.

These are C functions, and C functions often return their results by writing them into memory that we give them. `tcod.ffi.new("SDL_Rect *")` creates an empty `SDL_Rect`, the C structure that SDL uses for rectangles, and SDL fills it. `window.p` is the C pointer to the window, which is what SDL expects.

For the borders of the window, tcod does have a property: `window.border_size` returns the top, left, bottom and right borders. We only need the top one, the title bar. It is not part of the size of the window, but it takes space on the monitor, so we subtract it.

Now the function that uses it, after `usable_area()`:

```python
def fit_window(context: tcod.context.Context, tileset: tcod.tileset.Tileset) -> float:
    """Size the window for the smallest console at the largest zoom its monitor allows."""
    window = context.sdl_window
    assert window is not None
    x, y, width, height = usable_area(window)

    # On some screens (macOS Retina) a window point is more than one pixel
    density = tcod.lib.SDL_GetWindowPixelDensity(window.p)
    zoom    = fit_zoom(round(width * density), round(height * density), tileset)

    window_width  = round(tileset.tile_width  * config.SCREEN_WIDTH  * zoom / density)
    window_height = round(tileset.tile_height * config.SCREEN_HEIGHT * zoom / density)
    window.size     = (window_width, window_height)
    window.position = (x + (width - window_width) // 2, y + (height - window_height) // 2)
    return zoom
```

It chooses the zoom with `fit_zoom()`, gives the window the size of 80x50 tiles at that zoom, and centers it in the free space. It returns the zoom, which becomes the first choice of the player.

The comment about Retina screens is important on a Mac. There, the size and position of a window are measured in *points*, and one point can be two pixels. `fit_zoom()` works in pixels, so the space is multiplied by the density, and the size of the window is divided by it. On Windows and on most Linux desktops the density is 1, and these two operations change nothing.

In `run()`, the first choice of the player is no longer 1.0:

```diff
-    preferred_zoom = 1.0
+    preferred_zoom = fit_window(context, tileset)
     zoom           = min(preferred_zoom, max_zoom(context, tileset))
```

`max_zoom()` runs after `fit_window()`, so it measures the new window, and both zooms start equal.

!!! tip "Run it now"
    If you run the game now, the window opens in the center of the monitor, with its title bar visible, and fills most of the screen with the menu. On a monitor of 1920x1080 at 100%, that is zoom 1.5; on one of 2560x1440, zoom 2.25.

    If you have two monitors, move the window to the other one: it keeps its size, and the console stays as it is.

---

## Testing your work

Run the game with `uv run main.py` (or `python main.py`):

- [ ] The window opens in the center of the monitor, with the title bar visible, and shows 80x50 tiles
- [ ] Dragging a border shows more tiles, not larger ones, and the panel stays at the bottom
- [ ] Maximizing and restoring the window works the same way
- [ ] `Ctrl` and `+` make the tiles larger until 80x50 of them fill the window; `Ctrl` and `-` make them smaller, down to zoom 0.75
- [ ] After a large zoom, a smaller window lowers it, and a larger window brings it back
- [ ] The main menu, the help and the inventory are in the center of a large screen
- [ ] The help shows the zoom keys in a *Window* section
- [ ] After a zoom, or after making the window a little smaller, the panel shows no name until the mouse moves, and then the right one
- [ ] While aiming on a large screen, the cursor stops at the border of the view (with Part 21 Exercise 2, it moves over the whole map, and the view follows it), and a click goes to the tile under the pointer
- [ ] Floor 1 is in the center of any window
- [ ] A game saved before this part still loads, and the camera takes the size of the window

---

## Summary

The window no longer has a fixed number of tiles. Key additions:

- **`new_console()`**: a console with as many tiles as fit in the window at a zoom, never fewer than 80x50; `run()` creates it again on each `WindowResized`
- **Two zooms**: `preferred_zoom` is the choice of the player, `zoom` is that choice limited by the window; `Ctrl` and `+` or `-` change the choice in steps of 0.25
- **`fit_zoom()` and `max_zoom()`**: the largest zoom step that fits 80x50 tiles in a space, and in the window
- **`fit_window()`**: the first window fits the monitor, with SDL functions called through `tcod.lib` and `tcod.ffi`
- **The panel** gets its first row from the console in `Engine.render_hud()`; `HUD_Y` and the defaults of `y` in `hud.py` are gone
- **The camera** gets its size from the console in every frame; `VIEW_WIDTH`, `VIEW_HEIGHT` and their `assert` are gone
- **`GameState.last_console`**: a new console means a new size or zoom, so the position of the mouse is forgotten until it moves
- **The main menu** draws on a console of 80x50 tiles and copies it to the center of the screen

The rule behind all of it: nothing that draws on the screen may assume the size of the screen. It asks the console.

**File structure**:

```text
main.py                         ← modified
game/
├── __init__.py
├── actions.py
├── camera.py
├── dice.py
├── engine.py                   ← modified
├── exceptions.py
├── game_world.py
├── hud.py                      ← modified
├── game_states.py              ← modified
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
    ├── game_map.py
    ├── tile_types.py
    └── map_generator.py
```

---

## Exercises

The next parts assume you did these exercises. Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in, and when a later part builds on an exercise, it points out the code that comes from it.

1. **Remember the zoom**:

    The player chooses a zoom, closes the game, and the next time it starts with the zoom of the monitor again. Save `preferred_zoom` when the game closes, and use it the next time instead of the zoom that `fit_window()` returns.

    There is no file for settings yet, so create one, for example `savegames/zoom.txt`. It is an optional file: if it is missing or broken, the game must start with the zoom of the monitor, and never crash.

    ??? note "Reference implementation"
        The path goes in `game/data/config.py`, after the other paths:

        ```diff
         MORGUE_DIR = SAVE_DIR / "morgue"
        +ZOOM_PATH  = SAVE_DIR / "zoom.txt"  # Part-22. Exercise 1: Remember the zoom
        ```

        In `main.py`, two functions before `run()`. The file holds one number, so reading it is short, but every value that comes from a file needs a check:

        ```python
        # Part-22. Exercise 1: Remember the zoom
        def load_zoom() -> float | None:
            """Return the zoom saved by the last run, or None if there is no usable one."""
            if not config.ZOOM_PATH.exists():
                return None

            try:
                text  = config.ZOOM_PATH.read_text(encoding="utf-8-sig", errors="replace")
                steps = math.floor(float(text) / config.ZOOM_STEP)

            except (OSError, ValueError, OverflowError) as ex:
                logger.warning("Could not read the zoom from %s: %s", config.ZOOM_PATH, ex)
                return None

            zoom = steps * config.ZOOM_STEP
            if zoom < config.ZOOM_MIN:
                logger.warning("%s: %s is smaller than the smallest zoom, ignored.", config.ZOOM_PATH, zoom)
                return None

            return zoom


        # Part-22. Exercise 1: Remember the zoom
        def save_zoom(zoom: float) -> None:
            try:
                config.ZOOM_PATH.parent.mkdir(parents=True, exist_ok=True)
                config.ZOOM_PATH.write_text(f"{zoom}\n", encoding="utf-8")

            except OSError:
                logger.exception("Could not save the zoom.")
        ```

        `float()` accepts spaces and a line break around the number, but also `"nan"` and `"inf"`. `math.floor()` refuses both: it raises `ValueError` for `nan`, and `OverflowError` for an infinite number. A huge number such as `1e308` also ends there, because dividing it by 0.25 gives infinity. The same `except` catches all of them.

        `math.floor()` also rounds a value written by hand, such as `2.3`, down to a whole number of steps, so that the zoom keys move in steps of 0.25 again. A zoom too large for the window needs no check here: `run()` already limits it with `max_zoom()`.

        `encoding="utf-8-sig"` and `errors="replace"` are the same as for the graveyard file of Part 20 (Exercise 1): a player may edit this file too, with any editor.

        In `run()`, the saved zoom replaces the zoom of the monitor:

        ```diff
             preferred_zoom = fit_window(context, tileset)
        +
        +    # Part-22. Exercise 1: Remember the zoom
        +    saved_zoom = load_zoom()
        +    if saved_zoom is not None:
        +        preferred_zoom = saved_zoom
        +
             zoom           = min(preferred_zoom, max_zoom(context, tileset))
        ```

        The window still opens at the size that `fit_window()` chooses. If the saved zoom is smaller, the window shows more tiles; if it is larger, `min()` lowers it until the window grows.

        The zoom is saved where the game closes, in the `except SystemExit` of `run()`:

        ```diff
             except SystemExit:
        +        save_zoom(preferred_zoom)  # Part-22. Exercise 1: Remember the zoom
                 if on_exit is not None:
        ```

        We save `preferred_zoom`, not `zoom`. If the player closes the game with a small window, the game remembers the zoom they chose, not the one the window allowed.

2. **Reset the zoom**:

    Web browsers have a third zoom key: `Ctrl` and `0` return to the normal size. Add it: `Ctrl` and `0` return to the zoom that the game chose for the monitor at the start. Show it in the help, too.

    ??? note "Reference implementation"
        In `game/data/keys.py`, the keys and the help:

        ```diff
         ZOOM_OUT = (tcod.event.KeySym.MINUS, tcod.event.KeySym.KP_MINUS)
        +ZOOM_RESET = (tcod.event.KeySym.N0, tcod.event.KeySym.KP_0)  # Part-22. Exercise 2: Reset the zoom
        ```

        ```diff
             ("[ Ctrl ] + [ - ]", "Zoom out"),
        +    ("[ Ctrl ] + [ 0 ]", "Reset the zoom"),  # Part-22. Exercise 2: Reset the zoom
         ]
        ```

        `N0` is the `0` above the letters. A name cannot start with a digit in Python, so tcod adds the `N`.

        In `run()`, keep the zoom that `fit_window()` returns. With Exercise 1, it is no longer always the first preference:

        ```diff
        -    preferred_zoom = fit_window(context, tileset)
        +    default_zoom   = fit_window(context, tileset)  # Part-22. Exercise 2: Reset the zoom
        +    preferred_zoom = default_zoom
        ```

        And in the loop, before `zoom_change()`:

        ```diff
        +                # Part-22. Exercise 2: Reset the zoom
        +                if (
        +                    isinstance(event, tcod.event.KeyDown)
        +                    and event.mod & keys.ZOOM_MODIFIER
        +                    and event.sym in keys.ZOOM_RESET
        +                ):
        +                    preferred_zoom = default_zoom
        +                    zoom           = min(preferred_zoom, max_zoom(context, tileset))
        +                    console        = new_console(context, zoom)
        +                    continue
        +
                         change = zoom_change(event)
        ```

        The reset changes the preference, and the window limits it as always. If the player made the window smaller, the reset goes back to the default zoom as soon as the window is large enough.
