# Roguelike Tutorial: Python & tcod

> A step-by-step guide to building a classic roguelike in Python, that explains **why** each decision was made, not just **what** to type.

[![Read the tutorial](https://img.shields.io/badge/read%20the-tutorial-7e57c2?style=for-the-badge)](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/)

[![Built with Material for MkDocs](https://img.shields.io/badge/built%20with-Material%20for%20MkDocs-526CFE?logo=materialformkdocs&logoColor=white)](https://squidfunk.github.io/mkdocs-material/)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![tcod](https://img.shields.io/badge/tcod-21.2%2B-2b5797)](https://python-tcod.readthedocs.io/)
[![Tutorial: CC BY 4.0](https://img.shields.io/badge/tutorial-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)
[![Code: MIT](https://img.shields.io/badge/code-MIT-green)](https://opensource.org/licenses/MIT)

> [!NOTE]
> **Release candidate.** All chapters are written, but text, code and numbering may still change.

---

## What makes this tutorial different

Most roguelike tutorials show you *what* to type. This one leads with the *why*: every chapter opens with the design rationale (events → actions → engine, components, separation of concerns) before a single line of code. The goal is that by the end you don't just have a working game, you understand the architecture behind it well enough to extend or rewrite it on your own.

It targets **modern Python** (3.12+), the Pythonic **`tcod`** library, and **`numpy`**, with [`uv`](https://docs.astral.sh/uv/) for project setup.

## What you will build

A complete, playable roguelike featuring:

- 🗺️ Procedurally generated dungeons
- ⚔️ Turn-based combat with A\* pathfinding
- 🎒 Items and inventory
- ✨ Spells and targeting
- 🪜 Multiple dungeon levels with XP and level-ups
- 🛡️ Equipment (weapons and armor)
- 💾 Save and load
- 👹 A final boss and a summary of every run
- 🎥 A camera for maps bigger than the screen
- 🏹 Animated spells and ranged combat
- ⌨️ Keys the player can change
- 📦 A version you can share with friends who do not have Python

## Contents

| Part | Chapter |
| --- | --- |
| 0 | [Introduction and Setup](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-00.html) |
| 1 | [Drawing the @ and Moving It](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-01.html) |
| 2 | [Entities, the Map, and the Engine](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-02.html) |
| 3 | [Generating a Dungeon](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-03.html) |
| 4 | [Field of View](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-04.html) |
| 5 | [Monsters](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-05.html) |
| 6 | [Enemies That Hunt](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-06.html) |
| 7 | [Combat](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-07.html) |
| 8 | [The User Interface](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-08.html) |
| 9 | [The Item System](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-09.html) |
| 10 | [Inventory](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-10.html) |
| 11 | [Targeting](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-11.html) |
| 12 | [Area of Effect](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-12.html) |
| 13 | [The Main Menu](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-13.html) |
| 14 | [Save and Load](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-14.html) |
| 15 | [Controls](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-15.html) |
| 16 | [Dungeon Levels](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-16.html) |
| 17 | [Experience](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-17.html) |
| 18 | [Procedural Difficulty](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-18.html) |
| 19 | [An Ending](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-19.html) |
| 20 | [The Run Summary](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-20.html) |
| 21 | [A Camera for Bigger Maps](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-21.html) |
| 22 | [A Window of Any Size](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-22.html) |
| 23 | [Weapons and Armor](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-23.html) |
| 24 | [The Inventory Screen](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-24.html) |
| 25 | [Animations](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-25.html) |
| 26 | [Hits You Can See](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-26.html) |
| 27 | [Ranged Combat](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-27.html) |
| 28 | [Custom Keys](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-28.html) |
| 29 | [Packaging](https://darky-lucera.github.io/roguelike-tutorial-python-tcod/part-29.html) |

Plus three appendices on damage formulas, combat effects, and using graphics instead of characters.

## Tech stack

| Tool | Purpose |
| --- | --- |
| [Python 3.12+](https://www.python.org/) | Language |
| [tcod](https://python-tcod.readthedocs.io/) | Console rendering, FOV, pathfinding, input |
| [numpy](https://numpy.org/) | Tile arrays and fast map operations |
| [uv](https://docs.astral.sh/uv/) | Project and dependency management (game code) |
| [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) | Static site generator for this tutorial |

## Running the site locally

This repository contains the tutorial site (Markdown + MkDocs), not the game itself. The game is built step by step inside the chapters.

```bash
# 1. Clone
git clone https://github.com/Darky-Lucera/roguelike-tutorial-python-tcod.git
cd roguelike-tutorial-python-tcod

# 2. (Recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate      # Linux / macOS
.venv\Scripts\activate         # Windows PowerShell

# 3. Install the docs toolchain
pip install -r requirements.txt

# 4. Live preview at http://127.0.0.1:8000
mkdocs serve

# 5. Build the static site into site/
mkdocs build
```

## Deployment

Every push to `master` triggers a [GitHub Actions workflow](.github/workflows/pages.yml) that builds the site with MkDocs and publishes it to GitHub Pages. No manual steps required.

## Repository structure

```text
roguelike-tutorial-python-tcod/
├── v3/                   # tutorial source (Markdown, images, assets)
│   ├── index.md          # landing page
│   ├── part-00.md … part-29.md
│   ├── append-1.md … append-3.md
│   └── images/
├── mkdocs.yml            # MkDocs Material configuration and navigation
├── requirements.txt      # docs build dependencies
├── .github/workflows/    # GitHub Pages deployment
└── LICENSE
```

## Acknowledgements

This tutorial stands on the shoulders of the work that came before it. The text, code, and architecture here are original, but the chapter progression and many design decisions were informed by three earlier tutorials:

- [RogueBasin's Complete Roguelike Tutorial, using python3+libtcod](https://www.roguebasin.com/index.php/Complete_Roguelike_Tutorial,_using_python3+libtcod), for Python 3.6+ and the classic `libtcod` 1.6.0 API.
- [TStand90's original Roguelike Tutorial (2019)](https://rogueliketutorials.com/tutorials/tcod/2019/), for Python 3.5+.
- [TStand90's Yet Another Roguelike Tutorial](https://rogueliketutorials.com/tutorials/tcod/v2/) (v2, 2020), a rewrite for Python 3.7+ and `tcod` 11.13+.

## License

Dual-licensed (see [LICENSE](LICENSE)):

- **Tutorial content** (prose, explanations, diagrams): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Code examples**: [MIT](https://opensource.org/licenses/MIT)

Copyright © 2026 Carlos Aragonés (caragones).
