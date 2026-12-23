# Part 27: Ranged Combat

In **Parts 25 and 26** the spells learned to fly: a bolt, a fireball, and a dot that travel from the caster to the target. Only scrolls can do that, though, and scrolls run out. This part gives the player a bow, a new stat to aim it, and a reason to fear open rooms: an archer that shoots back.

---

## What You Will Build

By the end of Part 27, the dungeon holds a bow. Equip it and press **Space**: an arrow flies to the nearest enemy, flashes on impact, and does damage based on a new stat, **dexterity**. To pick another target, press **Tab** and aim; the arrow hits the first creature in its path. From floor 4, archers appear: they never move, but they shoot you every turn they can see you. When you level up, a fourth option raises your dexterity.

## Learning goals

In this part we will:

- Add a second attack stat, `dexterity`, with the same damage formula as melee
- Give `Equippable` a dexterity bonus and a `ranged` flag, so the bow is a weapon like the others
- Write `FireAction`, one action that the player and the monsters share, built on the animations of Parts 25 and 26
- Give the bow two keys: a quick shot at the nearest enemy, and an aimed shot with the target cursor
- Hit the first actor on the line of fire, not the tile the player picked
- Build the simplest ranged AI, a turret, in a few lines

!!! info "Where you stand"
    This part touches code from several exercises: the persistent item keys (Part 10 Exercises 3 and 4), `max_capacity` (Part 10 Exercise 2), the ghoul (Part 18 Exercise 2), and the inventory bonuses (Part 24 Exercise 1). The listings keep their marked lines; if you skipped one of those exercises, omit its lines.

---

## Background

This section is for reading; there is nothing to type yet. If you want to start building right away, skip to [Dexterity](#dexterity). You can come back here at any time, even after you finish the tutorial, when you know the game from the inside and some of these ideas will mean more.

### A second attack stat

The bow could use `strength`, like the sword. Then it would only be a sword with reach, and the best weapon would always be whichever has the bigger number. A separate stat makes the bow a different way to play. Every point you put into dexterity when you level up is a point you did not put into strength or defense, so a player who likes the bow builds a different character from a player who likes the sword.

The formula does not change. Melee damage since Part 7 is `attack² / (attack + defense)`; ranged damage is the same with `dexterity` in place of `attack`. Everything you learned about that curve still holds, and the balance tables do not need a new column.

The bow goes in the **weapon slot**. A bow takes both hands, so equipping it takes the sword out of your hand, and you cannot have both at full strength: you shoot with the bow, and in melee you fight with your bare strength. A bow is no use against an enemy next to you, so shooting at one becomes a punch. That is the decision this part adds to the game: when an enemy gets close, do you spend a turn to draw the sword?

### Who does the arrow hit?

When the player aims, they pick a target tile, but the arrow does not teleport there. It flies along the same Bresenham line as the spells of Part 25, and it stops at the **first actor** on that line. If an orc stands between you and the archer, the orc takes the arrow. Without this rule, the player could shoot "through" a monster that blocks a corridor, and the corridor would stop being a safe place to fight.

The monsters follow the same rule, because they use the same action. An archer behind an orc hits the orc. The game does not need special code for friendly fire; it comes for free when the player and the monsters share one set of rules.

### Archers as turrets

The simplest ranged monster never moves: if it can see you, it shoots; if not, it waits. This AI is only a few lines long, and it is still dangerous. Melee monsters must walk to you, and you choose where to meet them. An archer hits you while you deal with something else, so it changes how you move through a room: you look for a corner, or you rush it first.

!!! info "Why archers feel unfair"
    In many roguelikes, players fear ranged monsters more than stronger melee ones. A melee monster can only hit you if you stand next to it, so the player controls the fight. A ranged one removes that control. That is why games often give archers low hit points: they are a priority target, not a wall. Our archer has 10 HP, less than an orc.

---

## Dexterity

Open `game/entities/components/fighter.py`. Add `dexterity` to the constructor, after `strength`, with a default of zero so the monsters that do not shoot need no change:

```diff
     def __init__(
         self,
         hp: float,
         defense: float,
         strength: float,
+        dexterity: float           = 0.0,
         # Part-7. Exercise 2: Combat effect: critical hits
         critical_chance: float     = config.DEFAULT_CRITICAL_CHANCE,
         ...
     ) -> None:
         self.max_hp              = float(hp)
         self._hp: float          = float(hp)
         self.base_defense        = float(defense)
         self.base_strength       = float(strength)
+        self.base_dexterity      = float(dexterity)
```

Like `strength` and `defense` in Part 23, the stored value is the base, and a property adds the equipment bonus:

```diff
     @property
     def attack(self) -> float:
         return self.base_strength + self.entity.equipment.attack_bonus

+    @property
+    def dexterity(self) -> float:
+        return self.base_dexterity + self.entity.equipment.dexterity_bonus
```

`equipment.dexterity_bonus` does not exist yet; the next section adds it.

Then add `ranged_attack()` after `melee_attack()`:

```python
    def ranged_attack(self, target: Actor) -> None:
        damage = (self.dexterity * self.dexterity) / (self.dexterity + target.fighter.defense)

        attack_color = colors.PLAYER_ATTACK if self.entity.ai is None else colors.ENEMY_ATTACK
        MessageLog.add_message(
            f"{self.entity.name.capitalize()} shoots {target.name} for {damage:.1f} hit points.",
            attack_color,
        )
        target.fighter.take_damage(damage, source=self.entity)
```

It is `melee_attack()` with another stat and another verb. Only an actor with a bow calls it, and the bow gives dexterity, so the division never sees zero.

The critical hits of Part 7 Exercise 2 stay a melee rule here. If you want them on arrows too, copy the same block from `melee_attack()`.

---

## The bow: a ranged weapon

A bow needs two things that a sword does not have: a dexterity bonus, and a way to say "this weapon shoots". Add both to `game/entities/components/equippable.py`:

```diff
     def __init__(
         self,
         equipment_type: EquipmentType,
-        attack_bonus: float  = 0.0,
-        defense_bonus: float = 0.0,
+        attack_bonus: float    = 0.0,
+        defense_bonus: float   = 0.0,
+        dexterity_bonus: float = 0.0,
+        ranged: bool           = False,
     ) -> None:
-        self.equipment_type = equipment_type
-        self.attack_bonus   = attack_bonus
-        self.defense_bonus  = defense_bonus
+        self.equipment_type  = equipment_type
+        self.attack_bonus    = attack_bonus
+        self.defense_bonus   = defense_bonus
+        self.dexterity_bonus = dexterity_bonus
+        self.ranged          = ranged
```

In `game/entities/components/equipment.py`, add the bonus property after `defense_bonus`, in the same shape as the other two, and a property that says whether the actor can shoot:

```python
    @property
    def dexterity_bonus(self) -> float:
        bonus = 0.0

        if self.weapon and self.weapon.equippable:
            bonus += self.weapon.equippable.dexterity_bonus

        if self.armor and self.armor.equippable:
            bonus += self.armor.equippable.dexterity_bonus

        return bonus

    @property
    def has_ranged_weapon(self) -> bool:
        return bool(self.weapon and self.weapon.equippable and self.weapon.equippable.ranged)
```

The armor is checked too. No armor gives dexterity today, but a pair of archer's gloves would only need a template.

`ranged` is a flag, not a new `EquipmentType`. The bow still goes in the weapon slot; the flag only answers "can this actor shoot?". A new slot would let the player carry a sword and a bow at the same time, and the choice from the Background would disappear.

---

## Sprites, colors, and constants

Add the bow and the archer to `game/data/sprites.py`:

```diff
 OGRE    = "O"
 GHOUL   = "g"  # Part-18. Exercise 2: New monster: Ghoul
+ARCHER  = "a"
```

```diff
 LEATHER_ARMOR = "["
 CHAIN_MAIL    = "["
+BOW           = "}"
```

In `game/data/colors.py`, add a color for each, and one for the arrow at the end of the animation colors:

```diff
 OGRE                = Color(130, 110,  70)
+ARCHER              = Color(191, 127,  63)
```

```diff
 CHAIN_MAIL          = Color(139,  69,  19)
+BOW                 = Color(160, 110,  60)
```

```diff
 ENEMY_ATTACK_FLASH   = Color(255,  64,  64)
+ARROW                = Color(224, 224, 224)
```

The arrow has no sprite of its own. Like the lightning bolt, it uses the direction glyphs of Part 25 (`-`, `|`, `/`, `\`), so it looks like a short line that points where it flies. Unlike the bolt, it leaves no trail.

In `game/data/config.py`, add the level-up bonus and realign the block:

```diff
-LEVEL_STAT_HP       = 20.0
-LEVEL_STAT_STRENGTH = 1.0
-LEVEL_STAT_DEFENSE  = 1.0
+LEVEL_STAT_HP        = 20.0
+LEVEL_STAT_STRENGTH  = 1.0
+LEVEL_STAT_DEFENSE   = 1.0
+LEVEL_STAT_DEXTERITY = 1.0
```

---

## The bow template

!!! note "If you did the persistent-keys exercise (Part 10 Exercise 3)"
    Weapons use the number keys 1 to 5. The bow takes the next free one. If you did Exercise 4 too, add it to `game/data/keys.py` before you write the template:

    ```python
    BOW           = tcod.event.KeySym.N3
    ```

    Without Exercise 4, write the raw key in the template instead: `key = tcod.event.KeySym.N3`.

In `game/entities/factories.py`, add the bow after the sword:

```python
bow = Item(
    char       = sprites.BOW,
    color      = colors.BOW,
    name       = "Bow",
    equippable = Equippable(
        equipment_type  = EquipmentType.WEAPON,
        dexterity_bonus = 1.0,
        ranged          = True,
    ),
    # Part-10. Exercise 3: Persistent item keys
    key        = keys.BOW,
)
```

Give the player a little dexterity, so the bow is useful from the first floor where it appears:

```diff
-    fighter         = Fighter(hp=30.0, defense=2.0, strength=6.0),
+    fighter         = Fighter(hp=30.0, defense=2.0, strength=6.0, dexterity=2.0),
```

And make it a guaranteed spawn, between the leather armor and the sword:

```diff
 equipment_spawns = {
     dagger:        (1, 1),
     leather_armor: (2, 3),
+    bow:           (3, 4),
     sword:         (4, 5),
     chain_mail:    (6, 7),
 }
```

The numbers explain the choice. Against an orc (defense 1), each weapon does this much per hit:

| Weapon | Stat | Damage |
|---|---|---|
| Dagger | strength 6 + 2 | 7.1 |
| Bow | dexterity 2 + 1 | 2.2 |
| Sword | strength 6 + 4 | 9.1 |

The bow does less damage than the dagger, but it hits first: an orc that starts four tiles away takes three arrows before it reaches you. Those hits are free, and the table does not show them. That is why the bow's bonus is small: a weapon that hits from far away needs lower numbers than one that must get close. Each level you put into dexterity makes the arrows stronger.

!!! note "If you did Part 24 Exercise 1"
    `_item_display_name()` shows a weapon's attack bonus, so the bow would show up as "Bow (+0 attack)". Check the flag first:

    ```diff
         if equippable is None:
             return item.name

    +    if equippable.ranged:
    +        return f"{item.name} (+{equippable.dexterity_bonus:g} dexterity)"
    +
         if equippable.equipment_type == EquipmentType.WEAPON:
    ```

!!! warning "Old saves break again"
    `Fighter` has a new attribute, `base_dexterity`, and `Equippable` has two. A player from an old save has no `base_dexterity`, and the first time an arrow or the level-up menu reads it, the game stops with `AttributeError`. Delete your old save files and start a new game before you test, as in Part 23.

!!! tip "Run it now"
    If you run the game now, the bow exists, but it only appears on floor 3 or 4. To test it at once, cheat for a moment: in `equipment_spawns`, change the bow's band to `(1, 1)`. Floor 1 places its equipment in the starting room, so the bow (`}`) waits there next to the dagger.

    Pick up the bow and equip it. If you hold the dagger, the bow replaces it. Attack an orc: with no attack bonus, you fight with your bare strength. You cannot shoot yet; the next sections add that.

    When you are done, put the band back to `(3, 4)`.

---

## FireAction

An arrow flies along the line from the shooter to the tile you aim at, and it stops at the first actor on that line. But *when* do we look for that actor?

In an enemy turn, an archer shoots, and then the other monsters move, all before any animation plays (Part 25). An orc on the line can step aside, and another monster can step in. When the arrow starts to fly, the screen already shows them where they ended. So the arrow looks for its actor at that moment, not when the archer shoots. Then what you see is what happens: the orc that stepped aside lets the arrow pass, and the monster that stepped in takes it.

### Prepare an animation before it plays

Give `Animation` a method that runs once, just before its first update, in `game/animations.py`:

```diff
         self.elapsed   = 0.0
         self.visible   = True
+        self.prepared  = False
```

```diff
+    def prepare(self, game_map: GameMap) -> None:
+        """Called once, before the first update, when every actor has made its move."""
+
     def is_visible(self, game_map: GameMap) -> bool:
```

Most animations need nothing here, so the method does nothing by default. `Animations.update()` calls it, so it now needs the map:

```diff
     @classmethod
-    def update(cls, delta_time: float) -> None:
+    def update(cls, delta_time: float, game_map: GameMap) -> None:
         if config.ANIMATION_DURATION_SCALE <= 0.0:
             time_budget = math.inf
         else:
             time_budget = delta_time / config.ANIMATION_DURATION_SCALE

         while cls.playing:
+            for animation in cls.playing:
+                if not animation.prepared:
+                    animation.prepare(game_map)
+                    animation.prepared = True
+
             # min() returns the first of equal values, so ties end in the order they were added
```

```diff
     @classmethod
-    def finish_all(cls) -> None:
-        cls.update(math.inf)
+    def finish_all(cls, game_map: GameMap) -> None:
+        cls.update(math.inf, game_map)
```

The check runs on every pass of the loop, not only the first one, because a callback can add an animation in the middle of `update()`, like the flashes of Part 26. Nobody moves while animations play, so every animation of a turn sees the same positions: the ones where the turn ended.

In `game/game_states.py`, the three calls pass the map. The first is in `GameState.play_animations()`:

```diff
         # End now what needs no real time, so a key pressed right after the action is not lost
-        Animations.update(0.0)
+        Animations.update(0.0, self.engine.game_map)
```

The other two are in `AnimationState`:

```diff
     def update(self, delta_time: float) -> BaseGameState:
-        Animations.update(delta_time)
+        Animations.update(delta_time, self.engine.game_map)
```

```diff
         while isinstance(state, AnimationState):
-            Animations.finish_all()
+            Animations.finish_all(self.engine.game_map)
             state = state.on_done()
```

`Engine.take_turn()` (Part 25) calls `finish_all()` twice. In `game/engine.py`:

```diff
-        Animations.finish_all()
+        Animations.finish_all(self.game_map)
         self.handle_enemy_turns()
-        Animations.finish_all()
+        Animations.finish_all(self.game_map)
         self.end_turn()
```

Now `Projectile` can stop at the first actor on its line. Back in `game/animations.py`:

```diff
         trail: bool = False,
         on_finish: Callable[[], None] | None = None,
+        stop_at_actor: bool = False,
     ) -> None:
         self.path: list[list[int]] = tcod.los.bresenham(start, end).tolist()
-        distance = len(self.path) - 1
         super().__init__(
-            duration  = min(distance / config.PROJECTILE_SPEED, config.PROJECTILE_MAX_DURATION),
+            duration  = self.flight_time(),
             on_finish = on_finish,
         )
-        self.color = color
-        self.char  = char
-        self.trail = trail
+        self.color         = color
+        self.char          = char
+        self.trail         = trail
+        self.stop_at_actor = stop_at_actor
+
+    def flight_time(self) -> float:
+        distance = len(self.path) - 1
+        return min(distance / config.PROJECTILE_SPEED, config.PROJECTILE_MAX_DURATION)
+
+    def prepare(self, game_map: GameMap) -> None:
+        if not self.stop_at_actor:
+            return
+
+        for i in range(1, len(self.path)):
+            x, y = self.path[i]
+            if game_map.get_actor_at(x, y) is not None:
+                self.path = self.path[: i + 1]
+                break
+
+        self.duration = self.flight_time()
+        self.visible  = self.is_visible(game_map)
```

`prepare()` cuts the path at the first actor, starting after the shooter's own tile. A shorter path means a shorter flight, so the duration changes too, and so can the visibility that `Animations.add()` computed for the full line. The spells keep `stop_at_actor` off: they already know their target, and their flight does not change.

### The action

The player and the archer shoot with the same action. It lives in `game/actions.py`, which now also needs the Bresenham line and `Projectile`:

```diff
 from typing import TYPE_CHECKING

+import tcod.los
+
-from game.animations import Animations, Flash
+from game.animations import Animations, Flash, Projectile
 from game.data import colors, config
```

Add the class after `MeleeAction`:

```python
class FireAction(Action):
    """Shoot the equipped bow at the first actor on the line to (x, y)."""

    def __init__(self, x: int, y: int) -> None:
        self.x = x
        self.y = y

    def perform(self, engine: Engine, entity: Entity) -> None:
        assert isinstance(entity, Actor)
        game_map = engine.game_map

        if not entity.equipment.has_ranged_weapon:
            raise Impossible("You have no bow equipped.")

        if (self.x, self.y) == (entity.x, entity.y):
            raise Impossible("You cannot shoot yourself.")

        if not game_map.visible[self.x, self.y]:
            raise Impossible("You cannot target an area you cannot see.")

        if not game_map.has_line_of_sight(entity.x, entity.y, self.x, self.y):
            raise Impossible("You have no clear shot.")

        target = self.first_actor_on_line(engine, entity)
        if target is None:
            raise Impossible("There is nothing to shoot at.")

        dx = target.x - entity.x
        dy = target.y - entity.y
        if max(abs(dx), abs(dy)) <= 1:
            MeleeAction(dx, dy).perform(engine, entity)
            return

        arrow = Projectile(
            start         = (entity.x, entity.y),
            end           = (self.x, self.y),
            color         = colors.ARROW,
            stop_at_actor = True,
        )
        arrow.on_finish = lambda: self.flash(engine, entity, arrow.path[-1])
        Animations.add(arrow, game_map)

    def first_actor_on_line(self, engine: Engine, shooter: Actor) -> Actor | None:
        path = tcod.los.bresenham((shooter.x, shooter.y), (self.x, self.y)).tolist()
        for x, y in path[1:]:
            actor = engine.game_map.get_actor_at(x, y)
            if actor is not None:
                return actor

        return None

    def flash(self, engine: Engine, shooter: Actor, tile: list[int]) -> None:
        target = engine.game_map.get_actor_at(*tile)
        if target is None:
            return

        if shooter is engine.player:
            color = colors.PLAYER_ATTACK_FLASH
        else:
            color = colors.ENEMY_ATTACK_FLASH

        Animations.add(
            Flash(
                x         = target.x,
                y         = target.y,
                color     = color,
                on_finish = lambda: self.strike(shooter, target),
            ),
            engine.game_map,
        )

    def strike(self, shooter: Actor, target: Actor) -> None:
        if not target.is_alive:
            return

        shooter.fighter.ranged_attack(target)
```

This is the lightning scroll of Part 26 in a new place: **check now, apply on arrival**. `perform()` does every check, and each failure raises `Impossible` before anything changes, so a bad target costs no turn. Then the arrow flies, the target flashes, and `strike()` applies the damage. The flash uses the colors of a melee hit from Part 26: white when you shoot, red when an arrow hits you.

The checks are in order of what the player can fix. No bow: equip one. Your own tile: move the cursor. A tile out of sight or behind a wall: pick another. `has_line_of_sight()` is the helper from Part 12; it only looks at walls. Actors in the way are the job of `first_actor_on_line()`, which walks the same line from the tile after the shooter and returns the first actor it finds. If there is none, there is nothing to shoot at.

If that first actor is next to the shooter, there is no arrow: the action becomes a `MeleeAction`. The bow gives no attack bonus, so the punch uses only `strength`. The rule is the same for the player and the archers. You can still shoot a distant enemy while another one stands next to you, if the line is free.

The arrow walks the same line again in `prepare()`, so it ends at the first actor on the line when it starts to fly, not at the tile the player picked. When it lands, `flash()` looks at the last tile of its path to find who it hit. For your own arrows, both walks find the same actor, because nothing moves between your shot and the flight. They can only differ in an enemy turn.

`get_actor_at()` only returns living actors. So an arrow flies over the remains of an orc, and `flash()` finds no one if its actor died before the arrow landed: two archers shoot the same target in one turn, and the first arrow kills it. The `is_alive` guard in `strike()` covers the same case when the target dies during the flash.

An arrow can also land after its archer died, killed by another archer's arrow in the same turn. The arrow still hits. But a dead monster has no `ai` either, so the player test would give the dead archer the XP for its kill in `Fighter.die()` (Part 17), and the player's color for its message in `ranged_attack()`. Check that the source is alive too, in both places of `game/entities/components/fighter.py`:

```diff
-            if isinstance(source, Actor) and source.ai is None:
+            if isinstance(source, Actor) and source.ai is None and source.is_alive:
                 leveled_up = source.level.add_xp(self.entity.level.xp_given)
```

```diff
     def ranged_attack(self, target: Actor) -> None:
         damage = (self.dexterity * self.dexterity) / (self.dexterity + target.fighter.defense)

-        attack_color = colors.PLAYER_ATTACK if self.entity.ai is None else colors.ENEMY_ATTACK
+        is_player    = self.entity.ai is None and self.entity.is_alive
+        attack_color = colors.PLAYER_ATTACK if is_player else colors.ENEMY_ATTACK
```

The message keeps the archer's name: `die()` does not rename the actor, only the screen shows it as `remains of Archer`.

One odd case is left. In an enemy turn, a monster that takes a deadly arrow has already had its own turn when the arrow lands, so it can still hit you before it falls. It is rare, and Exercise 2 removes it.

`FireAction` does not raise `Impossible` from inside the callbacks. By the time the arrow lands, the turn is spent; there is no one to tell "no".

---

## Two keys: shoot and aim

A bow is a weapon you use every turn, so firing it must be quick. Picking a target with a cursor for every arrow would be tiring. So the bow gets two keys:

- **Space** shoots the nearest enemy you can see, at once. This is what you use most of the time.
- **Tab** opens the target cursor, for the times you want a different target: the archer at the back of the room, not the orc in front of you.

Both build the same `FireAction`, so both follow the same rule: the arrow stops at the first actor on its line.

Add the two commands to `game/data/keys.py`, after `DROP`:

```diff
 DROP      = Command([tcod.event.KeySym.D],      "Drop an item")
+FIRE      = Command([tcod.event.KeySym.SPACE],  "Shoot the nearest enemy")
+AIM       = Command([tcod.event.KeySym.TAB],    "Aim and shoot")
```

Put them in the help screen:

```diff
-    "Actions":     [PICKUP, INVENTORY, DROP, STAIRS, LOOK, CHARACTER, HELP, MAIN_MENU],  # Part-21. Exercise 2: Look mode
+    "Actions":     [PICKUP, INVENTORY, DROP, FIRE, AIM, STAIRS, LOOK, CHARACTER, HELP, MAIN_MENU],  # Part-21. Exercise 2: Look mode
```

If you skipped Part 21 Exercise 2, leave out `LOOK`.

No default key used the space bar or Tab until now. `key_label()` would show the space bar as an empty `[   ]`, because the space is a printable character, and Tab as `TAB`, the name of the key in `KeySym`. Give both a name in `_SPECIAL_KEY_NAMES`:

```diff
 _SPECIAL_KEY_NAMES = {
     tcod.event.KeySym.ESCAPE: "Esc",
+    tcod.event.KeySym.SPACE:  "Space",
+    tcod.event.KeySym.TAB:    "Tab",
```

In `game/game_states.py`, import the action:

```diff
     EscapeAction,
+    FireAction,
     ItemAction,
```

Then, in `MainGameState.event_keydown()`, after the drop key:

```diff
         if key in keys.DROP:
             return InventoryDropState(self.engine)

+        if key in keys.FIRE:
+            return self.shoot_nearest_enemy()
+
+        if key in keys.AIM:
+            return self.aim()
```

And add three methods to `MainGameState`, after `event_keydown()`:

```python
    def bow_ready(self) -> bool:
        if self.engine.player.equipment.has_ranged_weapon:
            return True

        MessageLog.add_message("You have no bow equipped.", colors.INVALID)
        return False

    def shoot_nearest_enemy(self) -> Action | None:
        if not self.bow_ready():
            return None

        player   = self.engine.player
        game_map = self.engine.game_map
        targets = [
            actor for actor in game_map.actors
            if actor is not player
            and game_map.visible[actor.x, actor.y]
            and game_map.has_line_of_sight(player.x, player.y, actor.x, actor.y)
        ]
        if not targets:
            MessageLog.add_message("No enemy in sight.", colors.INVALID)
            return None

        target = min(targets, key=lambda actor: player.distance(actor.x, actor.y))
        return FireAction(target.x, target.y)

    def aim(self) -> BaseGameState | None:
        if not self.bow_ready():
            return None

        MessageLog.add_message("Select a target.", colors.NEEDS_TARGET)
        return AimState(self.engine)
```

`aim()` opens a new state. Add it after `SingleRangedAttackState`:

```python
class AimState(SelectIndexState):
    """Asks the player to pick the tile to shoot at."""

    def on_index_selected(self, x: int, y: int) -> Action | None:
        return FireAction(x, y)
```

`shoot_nearest_enemy()` looks for its target like the lightning scroll of Part 11: the nearest visible actor. It also asks for a line of sight. The field of view and the Bresenham line do not always agree at the edge of a wall, and an enemy that you see but cannot hit would only waste the key press. `min()` with a `key` function returns the item with the smallest key, here the distance to the player.

`AimState` is a `SelectIndexState`, like the cursors of the scrolls since Part 11: the same cursor and the same keys. It only says what the chosen tile becomes: a `FireAction`. When the shot is done, the turn ends in `MainGameState`, as after any action from a targeting state.

Both check the bow first, so a player with a sword in hand gets the message at once, not after picking a target. `FireAction` checks it again, because the archer does not go through these keys. None of these messages costs a turn: the methods return `None`, and no action runs.

!!! tip "Run it now"
    If you run the game now, press Space with your starting dagger: the log says you have no bow. Then go down to floor 3 or 4 and find the bow (`}`). Equip it and press Space with a monster in sight: a white arrow flies to the nearest one, the tile flashes white, and the log shows the damage. Then press Tab, move the cursor onto a monster further away, and press Enter. If another monster stands on the line, that one takes the arrow.

---

## The archer

The archer's AI goes in `game/entities/components/ai.py`. It needs `FireAction` and `Impossible`:

```diff
-from game.actions import BumpAction, MovementAction
+from game.actions import BumpAction, FireAction, MovementAction
 from game.data import colors
 from game.entities.components.base_component import ActorComponent
+from game.exceptions import Impossible
```

Add the class after `HostileEnemy`:

```python
class ArcherEnemy(BaseAI):
    """Never moves. Shoots at the player whenever it can see them."""

    def perform(self, engine: Engine, entity: Actor) -> None:
        if not engine.game_map.visible[entity.x, entity.y]:
            return

        try:
            FireAction(engine.player.x, engine.player.y).perform(engine, entity)

        except Impossible:
            pass  # No clear shot this turn: the archer waits
```

`visible` is the player's field of view, the same test `HostileEnemy` uses since Part 6: if the player can see the archer, the archer can see the player. Then the archer tries to shoot, and lets `FireAction` decide. Every reason it can fail (a wall on the line, no bow) is a reason to wait, so the AI catches `Impossible` and does nothing. When another monster stands on the line, `FireAction` does not fail: the arrow hits that monster.

The template goes in `game/entities/factories.py`. It needs the `bow` template, so place it after the weapons, and move `monster_chances` below it too, just above `item_chances`. First the import:

```diff
-from game.entities.components.ai import HostileEnemy
+from game.entities.components.ai import ArcherEnemy, HostileEnemy
```

Then the archer and the moved table:

```python
# The archer carries a bow, so it is defined after the weapons
archer = Actor(
    char            = sprites.ARCHER,
    color           = colors.ARCHER,
    name            = "Archer",
    ai              = ArcherEnemy(),
    fighter         = Fighter(hp=10.0, defense=0.0, strength=2.0, dexterity=2.0),
    # Part-10. Exercise 2: Backpack growing scroll
    inventory       = Inventory(capacity=0, max_capacity=0),
    level           = Level(xp_given=60),
    equipment       = Equipment(weapon=bow),
)

# Spawn weights by floor: (floor_minimum, weight), sorted by floor
monster_chances = {
    troll:  [(1, 80), (6, 50), (9, 40)],
    orc:    [(1, 10), (3, 20), (5, 40), (7, 60), (9, 80)],
    archer: [(4, 15), (7, 25)],
    ogre:   [(6, 15), (7, 30), (8, 45), (9, 60)],
    ghoul:  [(6,  5), (8, 15), (9, 30)],  # Part-18. Exercise 2: New monster: Ghoul
}
```

If you skipped Part 10 Exercise 2, `Inventory` has no `max_capacity`. Do not delete the marked line, because `Actor` needs an inventory: write `inventory = Inventory(capacity=0),` instead.

`Equipment(weapon=bow)` puts the template bow in the archer's hand. `spawn()` makes a deep copy of the archer, and the bow inside it is copied too, so every archer carries its own bow. This is the "equipment for monsters" idea from the Part 23 Exercise 2 challenge, in its smallest form.

The stats make the archer fragile and annoying. With dexterity 2 and the bow's +1, it does 9 / (3 + defense) per arrow: 1.8 against your starting defense, 1.5 with leather armor. Next to you it can only punch, for 1.0. It has 10 HP and no defense, so one sword hit or four arrows kill it. It gives 60 XP, a little more than an orc, because reaching it costs hit points.

!!! tip "Run it now"
    If you run the game now, go down to floor 4 and look for a yellow-brown `a`. When it sees you, an arrow flies at you every turn, and the log shows each hit. Step behind a wall: the archer stops. If an orc walks between you and the archer, watch the orc take an arrow in the back.

---

## Level up: a fourth option

In `game/entities/components/level.py`, add the method after `increase_defense()`:

```python
    def increase_dexterity(self, amount: float = config.LEVEL_STAT_DEXTERITY) -> None:
        self.entity.fighter.base_dexterity += amount
        self.increase_level()
```

In `LevelUpState.on_render()`, add the option and make the panel two rows taller:

```diff
-        fighter        = self.engine.player.fighter
-        hp_bonus       = f"+{config.LEVEL_STAT_HP:g} HP"
-        strength_bonus = f"+{config.LEVEL_STAT_STRENGTH:g} strength"
-        defense_bonus  = f"+{config.LEVEL_STAT_DEFENSE:g} defense"
+        fighter         = self.engine.player.fighter
+        hp_bonus        = f"+{config.LEVEL_STAT_HP:g} HP"
+        strength_bonus  = f"+{config.LEVEL_STAT_STRENGTH:g} strength"
+        defense_bonus   = f"+{config.LEVEL_STAT_DEFENSE:g} defense"
+        dexterity_bonus = f"+{config.LEVEL_STAT_DEXTERITY:g} dexterity"
         options = [
-            ("a", "HP",       hp_bonus,       f"from {fighter.max_hp:g}"),
-            ("b", "Strength", strength_bonus, f"from {fighter.base_strength:g}"),
-            ("c", "Defense",  defense_bonus,  f"from {fighter.base_defense:g}"),
+            ("a", "HP",        hp_bonus,        f"from {fighter.max_hp:g}"),
+            ("b", "Strength",  strength_bonus,  f"from {fighter.base_strength:g}"),
+            ("c", "Defense",   defense_bonus,   f"from {fighter.base_defense:g}"),
+            ("d", "Dexterity", dexterity_bonus, f"from {fighter.base_dexterity:g}"),
         ]

         width  = 52
-        height = 13
+        height = 15
```

The rest of `on_render()` already loops over `options`, so the new row draws itself. In `event_keydown()`, handle the new key:

```diff
         elif index == 2:
             player.level.increase_defense()

+        elif index == 3:
+            player.level.increase_dexterity()
+
         else:
```

The character screen of Part 24 needs the new stat too. In `_character_text()`:

```diff
         ("Defense", _stat_text(fighter.base_defense,  equipment.defense_bonus)),
+        ("Dexterity", _stat_text(fighter.base_dexterity, equipment.dexterity_bonus)),
```

If you did Part 24 Exercise 2, put the new row before the `Weapon` and `Armor` rows, so that the stats stay together.

---

## Testing Part 27

Run the game with `uv run main.py` (or `python main.py`):

- [ ] Space or Tab without a bow shows "You have no bow equipped." and costs no turn
- [ ] The help screen (F1) lists `[ Space ]  Shoot the nearest enemy` and `[ Tab ]  Aim and shoot`
- [ ] With the bow, Space shoots the nearest visible enemy; with no enemy in sight it shows "No enemy in sight." and costs no turn
- [ ] The bow appears on floor 3 or 4, and equipping it replaces your melee weapon
- [ ] With the bow, Tab opens the target cursor; Esc cancels it with no turn spent
- [ ] An arrow flies to the target, the tile flashes (white for your arrows, red for the archer's), and the damage message comes after the flash
- [ ] Targeting your own tile, a tile out of sight, or an empty tile with no actor anywhere on the line shows a message and costs no turn
- [ ] With the bow, Space next to an enemy hits it with your bare hands: the log says "attacks", not "shoots", and no arrow flies
- [ ] With a wall between you and your target, the game says "You have no clear shot."; with a monster between you and your target, the first monster takes the arrow
- [ ] Archers appear from floor 4, never move, and shoot you every turn they can see you; next to you, they punch instead
- [ ] An archer stops shooting once you are out of its sight. Behind a wall it stops at once, because the arrow needs a clear line. If you leave its sight by walking away in the open, it can still shoot once on that turn: enemies see with the field of view from the start of the turn (Part 6)
- [ ] The level-up menu shows four options, and `d` raises your dexterity
- [ ] The character screen (`S`) shows your dexterity, with 1 point from equipment while the bow is equipped
- [ ] A new game saves and loads with an archer on the map

If all of this works, Part 27 is complete.

---

## Summary

The player can now fight from a distance, and so can the monsters. Key additions:

- **`dexterity`**: a second attack stat in `Fighter`, with the melee formula, raised by the bow and by a new level-up option
- **A ranged weapon**: `Equippable` has `dexterity_bonus` and a `ranged` flag; the bow takes the weapon slot, so it competes with the sword
- **`FireAction`**: one action for the player and the monsters; it checks at once, hits the first actor on the line, and applies the damage when the arrow lands; against an adjacent actor it becomes a melee attack
- **`prepare()`**: an animation hook that runs once before the first update; the arrow uses it to find its actor where the turn left everyone
- **Two keys**: Space shoots the nearest visible enemy, Tab opens `AimState`, a targeting cursor like the one of the scrolls (Part 11)
- **`ArcherEnemy`**: a turret AI that lets `FireAction` decide when it can shoot

**Local Class Diagram**:

![classes](images/classes/part27_local_classes.png)

**Full Class Diagram**:

![classes](images/classes/part27_classes.png)

**File structure**:

```text
main.py
game/
├── __init__.py
├── actions.py                  ← modified
├── animations.py               ← modified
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
│   ├── keys.py                 ← modified
│   └── sprites.py              ← modified
├── entities/
│   ├── __init__.py
│   ├── entity.py
│   ├── factories.py            ← modified
│   ├── render_order.py
│   ├── equipment_type.py
│   └── components/
│       ├── __init__.py
│       ├── ai.py               ← modified
│       ├── base_component.py
│       ├── consumable.py
│       ├── equipment.py        ← modified
│       ├── equippable.py       ← modified
│       ├── fighter.py          ← modified
│       ├── inventory.py
│       └── level.py            ← modified
└── map/
    ├── __init__.py
    ├── game_map.py
    ├── tile_types.py
    └── map_generator.py
```

---

## Exercises

Try each one on your own first. If one is too hard for now, do not let it stop you: where a reference solution is given, read it and type it in.

1. **Archers keep their distance**:

    A turret archer is easy prey once you reach it: it can only punch you, and you kill it. Make it step back instead. When the player is next to it, the archer moves to a free neighbor tile that is not next to the player, and spends its turn on that. If there is no such tile, it fights as before.

    ??? note "Reference implementation"
        In `ArcherEnemy.perform()`, try to step away before shooting:

        ```diff
                 if not engine.game_map.visible[entity.x, entity.y]:
                     return

        +        # Part-27. Exercise 1: Archers keep their distance
        +        if self.step_away(engine, entity):
        +            return
        +
                 try:
        ```

        And add the method to `ArcherEnemy`:

        ```python
            # Part-27. Exercise 1: Archers keep their distance
            def step_away(self, engine: Engine, entity: Actor) -> bool:
                player   = engine.player
                game_map = engine.game_map
                if max(abs(player.x - entity.x), abs(player.y - entity.y)) > 1:
                    return False

                for dx in (-1, 0, 1):
                    for dy in (-1, 0, 1):
                        x = entity.x + dx
                        y = entity.y + dy
                        if max(abs(player.x - x), abs(player.y - y)) < 2:
                            continue

                        if not game_map.is_walkable(x, y) or game_map.get_blocking_entity_at(x, y):
                            continue

                        MovementAction(dx, dy).perform(engine, entity)
                        return True

                return False
        ```

        The distance is the Chebyshev distance, the same "king's move" measure that `HostileEnemy` uses to decide when to attack. A tile at distance 2 from the player is out of melee reach, so the player must spend a turn to follow. In a corridor, the archer backs away one tile per turn; in a dead end it has nowhere to go and fights.

2. **One enemy at a time**:

    In an enemy turn, every monster acts before any animation plays. So a monster that an archer's arrow will kill can still attack you first. Add an option that plays the animations of each monster before the next one acts. It has a price: the turn gets slower, because two orcs that hit you now flash one after the other, with no overlap. So keep it off by default, and let the player choose.

    ??? note "Reference implementation"
        The option goes in `game/data/config.py`, after the other animation settings:

        ```diff
         ANIMATION_DURATION_SCALE = 1.0     # 0.0 resolves every animation at once
        +
        +# Part-27. Exercise 2: One enemy at a time
        +ONE_ENEMY_AT_A_TIME      = False   # True plays each monster's animations before the next one acts
        ```

        `handle_enemy_turns()` (`game/engine.py`) takes the list of monsters that have not acted yet. With the option on, it stops as soon as one of them starts an animation. First, a method that builds that list, after `end_turn()`:

        ```python
            # Part-27. Exercise 2: One enemy at a time
            def enemies(self) -> list[Actor]:
                return [actor for actor in self.game_map.actors if actor is not self.player]
        ```

        Then change the start of `handle_enemy_turns()`. The rest of it stays the same:

        ```diff
        -    def handle_enemy_turns(self) -> None:
        +    # Part-27. Exercise 2: One enemy at a time
        +    def handle_enemy_turns(self, waiting: list[Actor]) -> None:
                 if not self.player.is_alive:
                     return

        -        for actor in list(self.game_map.actors):
        +        while waiting:
        +            if config.ONE_ENEMY_AT_A_TIME and Animations.playing:
        +                return
        +
        +            actor = waiting.pop(0)
                     if actor.ai:
        ```

        `pop(0)` takes the first monster of the list, so they act in the same order as before.

        `take_turn()` plays the whole turn at once, so it repeats the call until nobody is waiting:

        ```diff
                 Animations.finish_all(self.game_map)
        -        self.handle_enemy_turns()
        -        Animations.finish_all(self.game_map)
        +        # Part-27. Exercise 2: One enemy at a time
        +        waiting = self.enemies()
        +        while waiting and self.player.is_alive:
        +            self.handle_enemy_turns(waiting)
        +            Animations.finish_all(self.game_map)
        +
                 self.end_turn()
        ```

        In `game/game_states.py`, `run_enemy_turns()` builds the list, and calls itself again after each pause. It needs `Actor` for the type hint:

        ```diff
         if TYPE_CHECKING:
             from game.engine import Engine
        -    from game.entities.entity import Item
        +    from game.entities.entity import Actor, Item
        ```

        ```diff
        -    def run_enemy_turns(self) -> BaseGameState:
        -        self.engine.handle_enemy_turns()
        +    # Part-27. Exercise 2: One enemy at a time
        +    def run_enemy_turns(self, waiting: list[Actor] | None = None) -> BaseGameState:
        +        if waiting is None:
        +            waiting = self.engine.enemies()
        +
        +        self.engine.handle_enemy_turns(waiting)
        +        if waiting and self.engine.player.is_alive:
        +            return self.play_animations(then=lambda: self.run_enemy_turns(waiting))
        +
                 return self.play_animations(then=self.finish_turn)
        ```

        `play_animations()` calls `then()` with no arguments, so the `lambda` carries the list into the next call. A monster that dies while it waits for its turn has no `ai` any more (Part 7), and `if actor.ai:` skips it.

        With the option off, the loop runs every monster, the list ends empty, and the turn is the same as before. To see the difference, set it to `True` and let an archer shoot a weak monster that stands next to you: the arrow kills it before it can hit you.
