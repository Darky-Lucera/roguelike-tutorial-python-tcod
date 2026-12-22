# Part 29: Packaging

The game is finished, but to play it, a friend needs Python, uv, and a copy of the project. This part turns the game into a folder that anyone can unzip and run with a double click.

## What You Will Build

By the end of Part 29, you have a `roguelike` folder with a `roguelike.exe` inside (`roguelike` on Linux) that runs on a computer without Python. Saved games and the `keys.toml` file of Part 28 sit next to the executable, where the player can find them.

## Learning goals

In this part we will:

- Build a program that runs without Python, with PyInstaller
- Keep the files that come with the game apart from the files the player writes
- Prepare the game folder for sharing

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [Install PyInstaller](#install-pyinstaller). You can come back here at any time, even after you finish the tutorial.

### What packaging does

Python does not compile a program into a single executable file. To run our game, a computer needs the Python interpreter, the libraries (tcod, with its copy of SDL, and numpy), and our own modules.

PyInstaller collects all of these into one folder and adds a small executable that starts the interpreter and runs `main.py`. This is usually called *freezing* a program. Nothing is translated to machine code: the game still runs on the same Python, only now the Python comes inside the folder.

!!! info "Why \"freezing\"?"
    The name is old. Since the 1990s, Python's source code has included a small tool called `freeze`, which turns a program and its modules into one executable. Later tools kept the word: cx_Freeze still has it in its name. PyInstaller itself grew out of an older tool, Gordon McMillan's *Installer*.

### One build per system

An executable only runs on the operating system where it was built. PyInstaller does not *cross-compile*: to get a Windows version, we build on Windows; to get a Linux version, we build on Linux.

On Linux there is one more detail: the executable needs a C library (glibc) at least as new as the one on the computer that built it. If you want the game to run on older Linux systems, build it on the oldest one you want to support.

PyInstaller also works on macOS, but this tutorial has not tested it there. macOS has its own rules for programs downloaded from the internet.

### Files that come with the game, and files that belong to the player

Until now, every file the game uses lived in the project folder. They are of two kinds:

- **Files that come with the game**: the font and the menu background in `res/`. The game only reads them, and every copy of the game has the same ones.
- **Files that belong to the player**: the saved game and the morgue files in `savegames/`, and `keys.toml`. The game or the player writes them, and they must survive when the game is closed, or replaced by a newer version.

This split is not special to games or to PyInstaller. An installed program should never write into the folder of its own resources: that folder can be read-only, or a new version can replace it. While we develop, both kinds of file live in the same project folder, so we never had to think about it. The executable makes the difference visible.

### One folder or one file

PyInstaller can build in two ways:

- `--onedir` builds a folder with the executable and an `_internal/` folder with everything else. It starts at once.
- `--onefile` builds a single executable. Each time it starts, it unpacks its contents to a temporary folder, runs from there, and deletes that folder on exit. It starts more slowly, and antivirus programs flag this kind of executable more often.

The sizes, with the versions this tutorial uses:

| System  | `--onedir` | `--onefile` |
| ------- | ---------- | ----------- |
| Windows | 59 MB      | 24 MB       |
| Linux   | 98 MB      | 37 MB       |

A single file looks easier to share, but a folder compressed into a zip file is about as small (25 MB on Windows), and it is how most games are shared. We use `--onedir`.

!!! info "Other tools"
    PyInstaller is the most used tool for this, but not the only one. [Nuitka](https://nuitka.net/) translates the Python code to C and compiles it, which can make the program a little faster. [Briefcase](https://briefcase.beeware.org/) builds installers and app packages for each system, including mobile ones. The ideas of this part apply to all of them.

---

## Install PyInstaller

PyInstaller is a tool we use to build the game, not a library the game needs to run. uv keeps these tools apart in a *development group*:

```bash
uv add --dev pyinstaller
```

The player never installs it: the built game does not contain PyInstaller.

!!! tip "Without uv"
    With pip, run `pip install pyinstaller` in the same virtual environment where tcod and numpy are installed. PyInstaller must see the same libraries as the game, because it copies them from there. Then run the commands below without `uv run` in front.

## The first build

From the project folder, run:

```bash
uv run pyinstaller --noconfirm --onedir --windowed --name roguelike --add-data "res:res" main.py
```

Each option has one job:

- `--noconfirm`: replace the output of an earlier build without asking.
- `--onedir`: build a folder, as decided in the Background.
- `--windowed`: on Windows, do not open a terminal window next to the game. Linux ignores it.
- `--name roguelike`: name the executable and its folder `roguelike` instead of `main`.
- `--add-data "res:res"`: copy the `res` folder into the build, as a folder also called `res`. PyInstaller finds our modules and libraries by following the imports, but it cannot know that the game opens files from `res/`.

!!! tip "`:` or `;` in `--add-data`"
    Older guides write `"res;res"` on Windows and `"res:res"` on Linux. Current versions of PyInstaller accept `:` on every system, so one command works everywhere.

The build takes about half a minute. It leaves three new things in the project folder:

- `build/`: PyInstaller's work folder. We never need it.
- `dist/roguelike/`: the game. This is the folder we will share.
- `roguelike.spec`: a file that records the options of the build. We always build from the command, so we do not need it.

The `.gitignore` that uv created in Part 0 already ignores `build/` and `dist/`. Add a line for the spec file:

```diff
 build/
 dist/
+*.spec
```

!!! tip "Run it now"
    If you open `dist/roguelike/roguelike.exe` now with a double click, you can check that the build works: the menu appears with its background, and the font looks the same as before. Start a game, take a few steps, and press `Esc` to save. Open the executable again: *Continue* loads the game.

    Now look at the `dist/roguelike/` folder. There is no `savegames/` folder next to `roguelike.exe`. The next section explains where the save went.

## Where the save went

The save is in `dist/roguelike/_internal/savegames/`. To see why, look at how `game/data/config.py` builds its paths since Part 13:

```python
_ROOT      = Path(__file__).parent.parent.parent
RES_DIR    = _ROOT / "res"
SAVE_DIR   = _ROOT / "savegames"
```

`__file__` is the path of the module that runs the line. PyInstaller stores our modules inside the build, and gives each one a `__file__` as if it lived in `_internal/`. So `_ROOT` is now `_internal/`. For `res/`, that is exactly right: `--add-data` put the folder there, and that is why the menu background loaded with no change.

For the player's files, it is wrong:

- `_internal/` holds the program's own files. When the player installs a new version of the game, they replace the whole folder, and the saved games go with it.
- To change the keys, the player would have to find `_internal/` and put `keys.toml` inside it, among hundreds of library files.
- With `--onefile` it is worse: `_ROOT` is the temporary folder, which is deleted when the game closes. The save is lost every time.

## Files next to the executable

The player's files should sit next to the executable. Python gives us its path in `sys.executable`. But we cannot use it every time: when we run `uv run main.py`, `sys.executable` is the Python interpreter inside `.venv/`, and saves would end up there.

PyInstaller tells us which case we are in: it adds an attribute `frozen` to the `sys` module, set to `True`. When we run with Python, that attribute does not exist.

Update the paths in `game/data/config.py`:

```diff
 from __future__ import annotations

+import sys
 from pathlib import Path

 # Paths
 _ROOT      = Path(__file__).parent.parent.parent
+
+# In a frozen executable, _ROOT is the folder of the bundled files (a temporary
+# one with --onefile), so files the player writes go next to the executable.
+if getattr(sys, "frozen", False):
+    _USER_DIR = Path(sys.executable).parent
+else:
+    _USER_DIR = _ROOT
+
 RES_DIR    = _ROOT / "res"
-SAVE_DIR   = _ROOT / "savegames"
+SAVE_DIR   = _USER_DIR / "savegames"
 SAVE_PATH  = SAVE_DIR / "savegame.sav"
 MORGUE_DIR = SAVE_DIR / "morgue"
-KEYS_PATH  = _ROOT / "keys.toml"
+KEYS_PATH  = _USER_DIR / "keys.toml"
```

`RES_DIR` keeps `_ROOT`: those files come with the game. `SAVE_PATH` and `MORGUE_DIR` are built from `SAVE_DIR`, so they move with it. When we run with Python, `_USER_DIR` is the project folder, as before: nothing changes while we develop, and `keys.toml` still goes next to `main.py`, as Part 28 said.

!!! tip "`getattr()` with a default value"
    `sys.frozen` would raise `AttributeError` when we run with Python, because the attribute does not exist there. `getattr(sys, "frozen", False)` reads the attribute if it exists and returns `False` if not. It is the usual way to ask about an attribute that only some situations add.

!!! note "If you did Part 20 Exercise 1 or Part 22 Exercise 1"
    `GRAVEYARD_PATH` and `ZOOM_PATH` are built from `SAVE_DIR`, so they move next to the executable too. There is nothing to change.

!!! tip "Run it now"
    Each build replaces the whole `dist/roguelike/` folder, with any saved game and `keys.toml` inside it. That is fine while you test.

    If you build again with the same command and open `dist/roguelike/roguelike.exe`, you can check the new paths: save with `Esc`, and a `savegames/` folder appears next to `roguelike.exe`. Copy the `keys.toml` you tested in Part 28 next to it too, and open the game again: `W`, `A`, `S`, `D` move the player.

!!! note "No terminal, no warnings"
    With `--windowed`, the game has no terminal. The warnings that Part 28 prints for a bad `keys.toml`, and the error if a save fails, go nowhere. If you did Part 28 Exercise 1, the key file problems appear on screen. [Exercise 3](#exercises) of this part writes the warnings to a file.

## Share the game

Before you share the game, build it once more and do not open it: your tests left a save and a `keys.toml` in `dist/roguelike/`, and the new build removes them. Then compress the folder into a zip file. On Windows, right-click it and compress it to a ZIP file; on Linux, run `zip -r roguelike.zip roguelike` inside `dist/`. The player unzips it anywhere they can write to, such as their desktop, and opens `roguelike.exe` (`roguelike` on Linux).

Two things can surprise the player the first time:

- **Windows SmartScreen**: Windows can show *Windows protected your PC* for a program downloaded from the internet that it does not know yet. The player clicks *More info* and then *Run anyway*; on some computers that button is missing, and only an administrator can allow the program. Signing the executable with a certificate helps, but it costs money and does not remove the warning at once, so most small games are not signed.
- **Antivirus programs**: some of them flag PyInstaller executables by mistake, because malware is sometimes built with the same tool. `--onedir` builds are flagged less often than `--onefile` ones.

When you share a new version, players unzip it into a new folder. Tell them to copy `savegames/` and `keys.toml` from the old folder before they delete it. A save from an older version may not load if the new code changed what a save holds, as the *Old saves break* boxes showed. The morgue files are plain text and always work.

If you want to share the game with more people, sites like [itch.io](https://itch.io/) host small games for free, and many roguelikes are shared there.

---

## Testing Part 29

- [ ] `uv run main.py` still saves to `savegames/` in the project folder
- [ ] The build finishes, and the game opens: on Windows, `roguelike.exe` with a double click and no terminal window; on Linux, `./roguelike` from a terminal inside `dist/roguelike/`
- [ ] The menu background and the font load in the built game
- [ ] `Esc` saves the game, and `savegames/` appears next to `roguelike.exe`; after reopening, *Continue* loads the game
- [ ] When the player dies, the morgue file appears in `savegames/morgue/` next to the executable
- [ ] A `keys.toml` next to `roguelike.exe` changes the keys
- [ ] A copy of the `roguelike/` folder in another place (or on a computer without Python) runs and saves next to its own executable

---

## Summary

The game is now a folder that anyone can run, without Python and without the project.

Key additions:

- **PyInstaller**: a development tool, installed with `uv add --dev`; one command builds the game folder
- **`--add-data`**: copies the files the game reads at run time, which PyInstaller cannot find by following imports
- **Two kinds of file**: files that come with the game stay inside the build (`_ROOT`); files the player writes go next to the executable (`_USER_DIR`), chosen with `sys.frozen`
- **Sharing**: zip the `dist/roguelike/` folder; build once for each operating system

**File structure** (the rest of `game/` does not change):

```text
.gitignore                      ← modified
pyproject.toml                  ← modified (PyInstaller in the dev group)
uv.lock                         ← modified
main.py
build/                          ← PyInstaller's work folder, ignored by Git
dist/
└── roguelike/                  ← the folder to share
    ├── roguelike.exe
    ├── _internal/
    ├── savegames/              ← created when the player saves
    └── keys.toml               ← optional, written by the player
game/
└── data/
    └── config.py               ← modified
```

---

## Exercises

Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in.

1. **A build script**:

    The build command is long, and it is easy to forget an option. Write a `build.py` file next to `main.py` that runs PyInstaller with the options of this part, and then compresses `dist/roguelike/` into a zip file whose name includes `config.VERSION`, such as `roguelike-0.1.0.zip`. Then the build is one short command, `uv run build.py`, and the way to build the game is saved in the project, not in someone's memory.

    ??? note "Reference implementation"
        PyInstaller can be called from Python with `PyInstaller.__main__.run()`, which takes the same options as the command, as a list. `shutil.make_archive()` builds the zip file:

        ```python
        # Part-29. Exercise 1: A build script
        from __future__ import annotations

        import shutil

        import PyInstaller.__main__

        from game.data import config


        def main() -> None:
            PyInstaller.__main__.run([
                "--noconfirm",
                "--onedir",
                "--windowed",
                "--name", "roguelike",
                "--add-data", "res:res",
                "main.py",
            ])

            archive = shutil.make_archive(f"dist/roguelike-{config.VERSION}", "zip", "dist", "roguelike")
            print(f"Created {archive}")


        if __name__ == "__main__":
            main()
        ```

        The `if __name__ == "__main__":` guard from Part 0 matters here: a tool that imports `build.py`, such as a type checker, must not start a build.

        The last two arguments of `make_archive()` say which folder to start from (`dist`) and what to put in the zip file (`roguelike`), so the zip file contains the `roguelike/` folder itself, not only its contents.

        If you check types with mypy, it asks for PyInstaller's type stubs. Install them with `uv add --dev types-pyinstaller`.

2. **An icon**:

    On Windows, the executable shows the PyInstaller icon. Give the game its own: use this one, or draw a square image of your own (256 x 256 pixels is a good size). Save it as `icon.png` next to `main.py`, and give it to PyInstaller with `--icon icon.png`. Linux executables have no icon, so this only changes the Windows build.

    ![The game icon](images/icon.png)

    [Download icon.png](images/icon.png){ download }

    ??? note "Hints"
        Windows icons use the `.ico` format. PyInstaller converts a `.png` for you, but it needs the Pillow library for that: add it with `uv add --dev pillow`. Without Pillow, the build stops with an error that says so.

        The icon goes next to `main.py`, not in `res/`: PyInstaller uses it while it builds, and the game never opens it.

3. **A log file**:

    The built game has no terminal, so its warnings are lost. When the game runs as an executable, send the log to a file, `savegames/game.log`. Keep the terminal while you develop. The game must still start if the file cannot be created.

    ??? note "Reference implementation"
        In `game/data/config.py`, add the path after the other paths:

        ```diff
         MORGUE_DIR = SAVE_DIR / "morgue"
         KEYS_PATH  = _USER_DIR / "keys.toml"
        +LOG_PATH   = SAVE_DIR / "game.log"  # Part-29. Exercise 3: A log file
        ```

        In `main.py`, add `import sys` at the top, and this function above `main()`:

        ```python
        # Part-29. Exercise 3: A log file
        def start_log_file() -> None:
            """Send the log to a file when the game runs without a terminal."""
            if not getattr(sys, "frozen", False):
                return

            try:
                config.SAVE_DIR.mkdir(parents=True, exist_ok=True)
                logging.basicConfig(
                    filename = config.LOG_PATH,
                    filemode = "w",
                    encoding = "utf-8",
                    format   = "%(asctime)s %(levelname)s %(name)s: %(message)s",
                )

            except OSError:
                # The log only helps to find problems; the game must start without it.
                return
        ```

        Call it first in `main()`, before the keys are loaded, so the key file warnings reach the file. If you did Part 28 Exercise 1, the next line is `problems = keys.load_bindings(...)` with its comment; put the call above both:

        ```diff
         def main() -> None:
        +    start_log_file()
             keys.load_bindings(config.KEYS_PATH)
        ```

        `logging.basicConfig()` sets up the log once, for every logger in the game: the warnings from `keys.py` and the save errors from `main.py` all go to the file. `filemode="w"` starts a new file on each run, so it never grows without limit, and it always shows the last run, which is the one the player complains about.

4. **Challenge: the player's data folder**:

    Saving next to the executable keeps the game *portable*: the player can carry the whole folder, with its saves, on a USB stick. But if the player puts the game in a folder they cannot write to, such as `C:\Program Files`, saving fails. Installed programs keep their player files in a folder of the user instead: `%APPDATA%` on Windows, `~/.local/share` on Linux.

    SDL, the library under tcod, knows that folder for each system. Change `_USER_DIR` so that the built game uses it. tcod gives access to SDL's C functions through `tcod.cffi`: `lib.SDL_GetPrefPath(org, app)` takes two byte strings, creates the folder if needed, and returns its path as a C string, which must be released with `lib.SDL_free()`. Think about the cost too: where will the player look for `keys.toml` now?

    ??? note "Reference implementation"
        In `game/data/config.py`, add the import at the top of the file, with the other imports:

        ```python
        from tcod.cffi import ffi, lib
        ```

        Then replace the `if` block with a function:

        ```python
        # Part-29. Exercise 4: The player's data folder
        def _user_dir() -> Path:
            """Return the folder for the files the player writes."""
            if not getattr(sys, "frozen", False):
                return _ROOT

            path = lib.SDL_GetPrefPath(b"Roguelike Tutorial", b"roguelike")
            if path == ffi.NULL:
                return Path(sys.executable).parent

            try:
                return Path(ffi.string(path).decode("utf-8"))

            finally:
                lib.SDL_free(path)


        _USER_DIR = _user_dir()
        ```

        On Windows, the folder is `C:\Users\<name>\AppData\Roaming\Roguelike Tutorial\roguelike\`. If SDL cannot find or create it, the function returns `NULL`, and the game falls back to the folder of the executable.

        The `finally` block releases the C string even if the decoding fails. Python's garbage collector does not know about memory that a C library returns, so we must release it ourselves.

        To answer the question: `keys.toml` now goes in that folder, which most players never open. A real game would tell the player where it is, for example on the help screen.

---

## The end

This is the last part of the tutorial. You started with an `@` on a black screen, and you now have a game with a dungeon, monsters, items, equipment, an ending, and a version you can give to friends. The appendices go further: other damage formulas and combat effects (Appendices 1 and 2), and graphics instead of characters (Appendix 3). It is your game now: change what you like.
