# Roguelike Tutorial: Python & tcod

A step-by-step guide to building a classic roguelike game in Python, using the [tcod](https://python-tcod.readthedocs.io/) library.

This tutorial is designed around a different goal than most: instead of just showing you *what* to type, it explains *why* each decision was made and *what* each concept means. Every chapter opens with the theory before the code.

!!! warning "Work in progress"
    This tutorial is not finished. I am still writing and reviewing it, so chapters can be reordered, split or renumbered, and the code in one chapter may change in a way that earlier chapters do not show yet.

    You are welcome to follow it, but expect changes at any time without notice.

!!! info "Coming from another tutorial?"
    - **vs. RogueBasin's classic Python+libtcod tutorial**: we use modern `tcod` (the current Python version of `libtcod`, which replaces the old `libtcodpy` bindings), Python 3.12+, and a more layered architecture (events → actions → engine).
    - **vs. Yet Another Roguelike Tutorial**: the structure is similar, but each chapter leads with the design rationale before the code, with more attention to *why* a pattern exists (components, separation of concerns, event flow) and not just *what* to type.

---

## What you will build

A complete, playable roguelike with:

- Procedurally generated dungeons
- Turn-based combat
- Items and inventory
- Spells and targeting
- Multiple dungeon levels with XP
- A final boss and a way to win
- A summary of every run, on screen and in a morgue file
- Equipment
- Animated spells
- Ranged combat: a bow, dexterity, and archers
- Save and load

By the end you will have a working game and, more importantly, an understanding of the architecture behind it.

---

## Prerequisites

- **Python**: You know functions, classes, and basic data structures. You don't need to be an expert.
- **No game development experience required.** This tutorial explains every new concept.
- **Tools**: We use [uv](https://docs.astral.sh/uv/) for project setup, which requires no prior knowledge.

---

## Tools and versions

| Tool | Version |
| --- | --- |
| Python | 3.12+ |
| tcod | 21.2.0+ |
| numpy | 2.4+ |
| Package manager | uv |

---

## How code is presented

**New files** are shown in full so you can read them top to bottom.

**Changes to existing files** use diff blocks to show exactly what changed:

```diff
-    console.print(x=1, y=1, text="@")
+    console.print(x=player.x, y=player.y, text=player.char)
```

Lines starting with `-` are removed. Lines starting with `+` are added.

---

## Table of contents (reviewing)

- [Part 0: Introduction and Setup](part-0.md): Install the tools, create the project, and verify everything runs.

- [Part 1: Drawing the @ and Moving It Around](part-1.md): Open a window, draw the player character, and move it with the keyboard.

- [Part 2: Entities, the Map, and the Engine](part-2.md): Introduce the Entity class, a numpy tile system, and the Engine as a central coordinator.

- [Part 3: Generating a Dungeon](part-3.md): Procedurally generate rooms and corridors; place the player in the first room.

- [Part 4: Field of View](part-4.md): Show only what the player can see; remember explored tiles.

- [Part 5a: Monsters](part-5.md): Define monsters as data, place them in the dungeon, and bump into them.

- [Part 5b: Enemies That Hunt](part-6.md): Give enemies an AI and a turn after the player's, and let them find a path to you with A*.

- [Part 6: Combat](part-7.md): Add HP, attack stats, corpses, and player death.

- [Part 7: The User Interface](part-8.md): Build the HUD: health bar, message log, and mouse-hover entity names.

- [Part 8a: The Item System](part-9.md): Add items to the dungeon as a new entity type, with an ownership model for floor and inventory.

- [Part 8b: Inventory](part-10.md): Let the player pick up, use, and drop items through a letter-keyed inventory overlay.

- [Part 9a: Targeting](part-11.md): Add a targeting cursor, a lightning scroll, and a confusion scroll.

- [Part 9b: Area of Effect](part-12.md): Add a fireball whose preview stops at walls and fades at the edge, like its damage.

- [Part 10a: The Main Menu](part-13.md): Add a main menu with background art, and make game states return the next state.

- [Part 10b: Save and Load](part-14.md): Save the game with pickle, continue it from the menu, and delete the save on death.

- [Part 10c: Controls](part-15.md): Turn every key into a command with a description, and open a help screen with `F1`.

- [Part 11a: Dungeon Levels](part-16.md): Add stairs, new dungeon floors, and floors that stay as you left them.

- [Part 11b: Experience](part-17.md): Earn XP from kills, level up with a stat choice, and show an XP bar.

- [Part 12a: Procedural Difficulty](part-18.md): Scale encounter difficulty with floor-keyed weighted spawn tables.

- [Part 12b: An Ending](part-19.md): Add a final floor with a boss, let monsters drop loot, and win the game by picking up the prize.

- [Part 12c: The Run Summary](part-20.md): Count turns and kills, show the run on the final screen, and write a morgue file for every run.

- [Part 12d: A Camera for Bigger Maps](part-21.md): Let floors grow larger than the window, with a view that follows the player.

- [Part 12e: A Window of Any Size](part-22.md): Show more of the map in a larger window, let the player choose the zoom, and open a window that fits the monitor.

- [Part 13a: Weapons and Armor](part-23.md): Add weapons and armor with attack and defense bonuses, each piece placed once per run.

- [Part 13b: The Inventory Screen](part-24.md): Group the inventory into equipped gear, spare gear, and items, with number keys for gear, and add a character screen.

- [Part 13c: Animations](part-25.md): Make the lightning bolt fly to its target, and apply its damage only when the animation ends.

- [Part 13d: Hits You Can See](part-26.md): Flash the target of every hit, and animate the fireball and the confusion scroll.

- [Part 13e: Ranged Combat](part-27.md): Add dexterity, a bow, and archers that shoot back; arrows hit the first creature on their path.

- [Part 28: Big Monsters](part-28.md) (not written yet): A boss that fills several tiles.

- [Part 29: A Telegraphed Attack](part-29.md) (not written yet): The boss marks the tiles it will hit one turn ahead.

- [Part 10d: Custom Keys](part-30.md): Let the player change any key from a small TOML file, and warn about mistakes in it.

- [Part 31: Packaging](part-31.md) (not written yet): Turn the game into a program you can share.

---

## Appendices (WIP)

- [Appendix 1: Damage Formulas](append-1.md)
- [Appendix 2: Combat Effects](append-2.md)
- [Appendix 3: Consumable Scaling (WIP)](append-3.md)
- [Appendix 4: Advanced Dungeon Generation Ideas (WIP)](append-4.md)
- [Appendix 5: Designing Enemies with Personality (WIP)](append-5.md)
- [Appendix 6: Designing Equipment with Personality (WIP)](append-6.md)
- [Appendix 7: Using Graphics Instead of Characters](append-7.md)
- [Appendix 8: Animations and Visual Effects (WIP)](append-8.md)
- [Appendix 10: Localization](append-10.md)

---

## Acknowledgements

This tutorial would not exist without the work that came before it. The text, code, and architecture here are original, but the overall chapter progression and many design decisions were informed by three earlier tutorials I learned from:

- **[RogueBasin's "Complete Roguelike Tutorial, using python3+tcod"](https://www.roguebasin.com/index.php/Complete_Roguelike_Tutorial,_using_python3+tcod)**: the long-running community tutorial built on the classic `libtcod` API.
- **TStand90's original Roguelike Tutorial (2019)**: an early Python + `libtcod` rewrite that popularized this chapter structure.
- **TStand90's "[Yet Another Roguelike Tutorial](https://rogueliketutorials.com/)" (v2, 2020)**: the modern `tcod` rewrite hosted at [rogueliketutorials.com](https://rogueliketutorials.com/).

This "v3" rewrite targets Python 3.12+ with `numpy`, leads each chapter with the design rationale before the code, unifies the codebase, and adds original appendices. Any mistakes here are mine, not theirs.

---

## Analytics and privacy

This site uses Google Analytics to collect anonymous usage statistics. No personal data is collected or stored.

The only thing tracked is which pages are visited and in what order. This helps answer questions like: do readers finish the tutorial? Which parts get the most traffic? Where do people stop?

There are no ads, no user accounts, no cookies used for tracking individuals, and the data is never shared or sold. If you prefer not to be tracked, a browser extension like [uBlock Origin](https://ublockteam.github.io/uBlockOrigin/) will block Google Analytics automatically.
