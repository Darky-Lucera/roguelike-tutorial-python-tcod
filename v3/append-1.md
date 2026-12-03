# Appendix 1: Damage Formulas

Combat numbers are not only balance data. The formula itself decides how readable combat feels, how useful defense is, and how hard it is to keep enemies relevant across several dungeon levels.

This appendix compares several damage formulas used in, or inspired by, video game combat systems. The goal is not to find a universal best formula, but to understand what each one does mathematically and what kind of game experience it tends to create.

The most important design question is how combat should feel, and in particular whether a hit may ever deal zero damage. That depends on the formula itself, not on how large the numbers are: pure subtraction can reach zero at any scale. Stat scale still matters. A formula that works well with `attack = 8` and `target.defense = 3` can break when both numbers grow to three digits. But scale is a secondary question once you have decided how defense should behave.

[Cross-Formula Adjustments](#cross-formula-adjustments) covers rules that work with any of the formulas: minimum damage, rounding, variance, caps, critical hits, and more.

!!! tip "Where to experiment"
    The damage formula in the tutorial lives in `Fighter.melee_attack()` in `game/entities/components/fighter.py`. `attack` in the formulas below corresponds to `self.attack`, and `target.defense` to `target.fighter.defense`. To try an alternative, replace the line that computes the damage in that method.

---

## 1. Simple Linear Formula

```python
damage = max(0.0, attack - target.defense)
```

This is the simplest formula, and the one most tutorials use first: easy to read and easy to debug. If the attacker has `5` attack and the defender has `2` defense, the result is `3` damage. There is no hidden curve. Part 6 of this tutorial starts from it too, but uses the attacker-scaled formula (section 3) instead, because defense can grow past attack. [What This Tutorial Uses](#what-this-tutorial-uses) shows why with the game's own numbers.

Traditional roguelikes usually keep combat numbers small and readable instead of using large percentage curves, although many of them use armor to avoid hits rather than to reduce damage (see [Other Adjustments](#other-adjustments)). When armor does reduce damage, this formula fits that design style: numbers stay small, outcomes are easy to inspect, and players can reason about armor quickly.

![Simple Linear Formula](images/formulaLinear.png)

### Intuition

The target's defense subtracts directly from incoming damage. Every point of defense prevents exactly one point of damage.

That makes equipment and stats very transparent: `+1 defense` means "take one less damage from each hit." For a teaching project, this clarity is valuable.

The formula is sensitive to absolute differences. `attack = 10` against `target.defense = 8` deals `2` damage, while `attack = 100` against `target.defense = 98` also deals `2` damage.

Mathematically that is consistent, but the game can feel strange. A high-attack character fighting a high-defense target may still produce tiny damage numbers if both stats grow at the same pace. The problem gets worse when HP grows together with attack and defense, as it usually does. Two high-level characters that deal 2 damage per hit and have 200 HP each need a hundred turns to finish a single fight. The formula has not broken, but the gameplay has.

The opposite problem also appears: if attacker power grows faster than target defense, damage grows without resistance. There are no diminishing returns and no ratio-based control.

### Advantages

- Very easy for players and designers to understand.
- Very easy to implement and inspect in a debugger.
- Works well when attacker and target stats stay small.
- Makes each point of defense feel concrete and predictable.

### Disadvantages

- Damage reaches `0` when `target.defense` equals or exceeds `attack`.
- Scales poorly when stats grow a lot.
- Can create harsh thresholds where an enemy goes from dangerous to harmless after one or two defense upgrades.

---

## 2. Smoothed Formula with a Scale Constant

```python
damage = (attack * K) / (K + target.defense)
```

This formula makes defense reduce damage by a percentage-like curve instead of subtracting a fixed amount. A version of this pattern appears in many commercial RPGs and online games: rather than blocking a fixed number of points, armor reduces a fraction of incoming damage. It became common in games where stats grow across dozens of levels and pure subtraction would make high-defense characters completely immune to weak enemies.

The constant `K` gives the curve an easy reference point: when `target.defense = K`, damage is half of `attack`. Multiples of `K` continue that pattern: `2 * K` defense reduces damage to one third of `attack`, `3 * K` defense reduces it to one quarter, and so on.

In general:

```text
target.defense = N * K  ->  damage = attack / (N + 1)
```

**K = 5**:
![Smooth Scaled Formula K=5](images/formulaSmoothScaled5.png)

**K = 10**:
![Smooth Scaled Formula K=10](images/formulaSmoothScaled10.png)

### Intuition

`K` defines the defense scale of the game. It answers this question:

> How much defense should cut incoming damage in half?

If `K = 10`, then `10` defense halves damage. If `K = 50`, then `50` defense halves damage.

`K` must be a positive number. A value at or below zero does not describe a useful defense scale: `K = 0` makes every hit against a positive defense deal nothing and divides by zero when `target.defense = 0`, and a negative `K` produces meaningless results.

Defense always helps, but it has diminishing returns. Going from `0` to `10` defense matters a lot when `K = 10`; going from `100` to `110` matters much less.

There is another way to read the same curve. The damage reduction has diminishing returns, but the time you survive grows at the same rate with every point of defense: with `K = 10`, each point of defense makes your HP last 10% longer. League of Legends uses this formula with `K = 100` for armor, and its wiki explains it in exactly these terms: every point of armor adds 1% to a champion's effective health.

### Advantages

- Defense never naturally reduces damage to zero.
- Damage changes smoothly instead of hitting hard thresholds.
- `K` gives designers a direct tuning knob for the whole curve.
- Works better than the linear formula when defense can grow over time.

### Disadvantages

- Less intuitive than direct subtraction.
- A poorly chosen `K` can make defense feel either useless or overpowering.
- Needs rounding if we use integer damage.
- `K` only fits one range of defense values. If defense grows far beyond `K`, defense becomes too strong; if it stays far below `K`, defense barely matters. Changing the stat scale means choosing `K` again.
- It divides by `K + target.defense`, which can reach zero if defense can go negative. See [Guarding the Divisor](#guarding-the-divisor).

For example, with `attack = 20`, the same defense value means very different things depending on `K`:

| Target defense | `K = 5` | `K = 10` | `K = 25` |
| ---: | ---: | ---: | ---: |
| `0` | `20.0` | `20.0` | `20.0` |
| `5` | `10.0` | `13.3` | `16.7` |
| `10` | `6.7` | `10.0` | `14.3` |
| `25` | `3.3` | `5.7` | `10.0` |
| `50` | `1.8` | `3.3` | `6.7` |

A small `K` makes even low defense values strong. A large `K` makes the same defense value feel softer.

The important point is that `K` is an explicit assumption about stat scale. If your game uses attack and defense values around `5` to `20`, then `K = 10` can be reasonable. If your game uses values around `200`, `K = 10` will make defense reduce damage far too much unless defense values are tuned carefully.

---

## 3. Attacker-Scaled Formula

```python
damage = (attack * attack) / (attack + target.defense)
```

This is the formula `Fighter.melee_attack()` uses in the tutorial's main path, from Part 6 onward (`target.defense` is `target.fighter.defense` in the actual code). It is similar to the previous one, but replaces the fixed constant `K` with the attacker's own `attack` value.

Starting from:

```python
damage = (attack * K) / (K + target.defense)
```

If we set:

```python
K = attack
```

We get:

```python
damage = (attack * attack) / (attack + target.defense)
```

The key idea is that the relevant question is no longer "how much defense do you have?" but "how much defense do you have *relative to your attacker*?" This makes the formula useful in games where enemies cover a wide range of power, and a single global constant would be hard to tune for all of them.

![Attacker Scaled Formula](images/formulaAttackerScaled.png)

### Intuition

The defense scale follows the attacker. A high-attack creature requires proportionally high defense to reduce its damage. A low-attack creature is affected strongly by even modest defense.

When `target.defense` equals `attack`, damage is cut in half:

```text
damage = attack / 2 when target.defense = attack
```

This makes the formula relative. Defense is not judged against a global constant, but against the offensive level of the attacker.

### Advantages

- Automatically adapts to different attacker scales.
- Avoids hard zero-damage thresholds.
- Keeps defense meaningful relative to the attacker.
- Reduces the need to pick a global `K`.
- Works well when attacker values vary widely across enemies or levels.

### Disadvantages

- Harder to explain than linear subtraction.
- Still needs rounding if we use integer damage.
- Very high attack values make moderate defense less effective, because the curve scales with attack.
- Designers lose the simple global tuning knob that `K` provided.
- It divides by `attack + target.defense`, which is zero when both values are zero. See [Guarding the Divisor](#guarding-the-divisor).

Because the formula is relative to `attack`, the same percentages work at any stat scale:

| Target defense | Damage result |
| ---: | ---: |
| `0%` of attack | `100%` of attack |
| `25%` of attack | `80%` of attack |
| `50%` of attack | `67%` of attack |
| `100%` of attack | `50%` of attack |
| `200%` of attack | `33%` of attack |

So an enemy with `10` attack deals `5` damage against `10` defense, and an enemy with `100` attack deals `50` damage against `100` defense.

This is useful when enemies across the game have very different attack values. With the tutorial's stats and `5` defense, an ogre (`6` attack) still deals about 55% of its attack, while a troll (`3` attack) deals only about 38%.

---

## Cross-Formula Adjustments

The rules in this section are independent of which formula you choose. They can be layered on top of any of the formulas above.

### Minimum Damage

All formulas discussed here can produce zero damage: the linear formula when `target.defense >= attack`, and the smoothed formulas when defense grows large relative to the attacker and the result is rounded down to zero. Whether to guarantee a minimum hit is a design decision.

Consider a horde of weak enemies. There are so many of them that they should be able to hurt you, but if their attack is too low to overcome your defense, every hit deals zero and the threat disappears entirely. A minimum damage rule keeps weak enemies relevant without changing the base formula.

Treat the minimum as a named constant, not a magic number embedded directly in the formula.

- **Fixed minimum** keeps every successful hit relevant:

    ```python
    damage = max(MIN_DAMAGE, formula_result)
    ```

    `MIN_DAMAGE = 1.0` is the most common choice. Defense can then never block everything, but very weak attackers can also keep wearing down very strong defenders, one point at a time.

- **Percentage-based minimum** scales with the attacker:

    ```python
    damage = max(MIN_DAMAGE_RATIO * attack, formula_result)
    ```

    `MIN_DAMAGE_RATIO = 0.1` guarantees at least 10% of the attacker's `attack` always gets through. The floor grows with the attacker, so it stays proportional across a wide range of values.

    This is usually the better choice when attack values can vary a lot.

### Guarding the Divisor

The two smoothed formulas divide by a sum. If that sum is zero, Python raises `ZeroDivisionError` and the game crashes. If the sum is negative, the result makes no sense: a hit that heals, or a huge hit.

- **Attacker-scaled formula**: `attack + target.defense` is zero when both values are zero. In this tutorial every monster has a positive attack, so it never happens. But an actor with `attack = 0` (a harmless creature, or a curse that lowers attack to zero) hitting a target with `defense = 0` would crash the game.
- **Both smoothed formulas**: if an effect can lower defense below zero (acid, a curse), the divisor can reach zero or become negative.

Guard the values where the damage is computed, instead of trusting that they will always be valid:

```python
defense = max(0.0, target.defense)
if attack <= 0.0:
    damage = 0.0
else:
    damage = (attack * attack) / (attack + defense)
```

With defense limited to `0` or more and a positive attack, the divisor is never smaller than `attack`. If you want negative defense as a real mechanic ("this target takes extra damage"), model it separately, for example as a damage multiplier, instead of letting it flow into the formula.

### Rounding

This tutorial stores both damage and HP as floats and shows one decimal (`{damage:.1f}`), so it never rounds: the decimal value is the result. Rounding is only a question if you prefer whole-number damage. It matters most for the smoothed formulas, because their division produces non-integer results. The linear formula with integer stats never produces decimals, but rounding can still appear there once you add multiplicative variance.

- **Round down** (`int()` or `math.floor()`): predictable, slightly favors the defender. The most common default.

- **Round up** (`math.ceil()`): keeps attacks more threatening, slightly favors the attacker.

- **Round to nearest** (`round()`): smoother on average, but less transparent to the player.

!!! warning "Python's `round()` uses bankers' rounding"
    Exact `.5` values do not always round up. They round to the nearest **even** number, so the direction depends on the neighbor:

    ```python
    round(1.5) == 2
    round(2.5) == 2
    round(3.5) == 4
    round(4.5) == 4

    round(1.4999) == 1
    round(2.4999) == 2
    ```

    This rarely affects gameplay, but it can surprise you when checking examples by hand.

    If you specifically want the familiar "round half up" rule, and since damage is never negative, a one-liner is enough (these are not safe for negative inputs):

    ```python
    import math

    def round_half_up_positive(x):
        return math.floor(x + 0.5)

    def round_half_down_positive(x):
        return math.ceil(x - 0.5)
    ```

    Now the same `.5` cases behave predictably:

    ```python
    round_half_up_positive(1.5) == 2
    round_half_up_positive(2.5) == 3
    round_half_up_positive(3.5) == 4
    round_half_up_positive(4.5) == 5

    round_half_down_positive(1.5) == 1
    round_half_down_positive(2.5) == 2
    round_half_down_positive(3.5) == 3
    round_half_down_positive(4.5) == 4
    ```

    For game damage this is rarely worth it; use it only if exact `.5` ties are visible and bother players.

A common pattern combining rounding with a minimum:

```python
damage = max(MIN_DAMAGE, round(formula_result))
```

### Damage Variance

Adding variance makes repeated attacks feel less mechanical. The same attacker against the same defender produces slightly different results each time.

- **Multiplicative variance** scales with the result:

    ```python
    variance = random.uniform(0.85, 1.15)
    damage = max(MIN_DAMAGE, formula_result * variance)
    ```

- **Additive spread** uses a fixed range:

    ```python
    spread = random.uniform(-SPREAD, SPREAD)
    damage = max(MIN_DAMAGE, formula_result + spread)
    ```

Multiplicative variance stays proportional at any damage level. Additive spread has more relative impact at low damage values than at high ones.

Some games tie the variance range to attacker skill: a character with high dexterity or long experience with a weapon type produces more consistent damage, while the damage of an untrained character varies a lot. In practice this means replacing the fixed bounds (`0.85, 1.15`) with values that narrow as the relevant skill increases. Both stats can contribute at once, or either one alone.

**The trade-off is transparency**:

Variance makes individual hits harder to predict, which adds surprise but reduces the player's ability to plan. Turn-based games with small HP pools, like this tutorial, often skip variance because each hit matters and predictability helps the player understand cause and effect.

### Other Adjustments

These rules can be combined with any of the formulas discussed here:

- **Maximum damage**: cap the result so that extreme attack values cannot kill in one hit. Useful when attack can grow without a natural ceiling.
- **Armor penetration**: subtract only a fraction of `target.defense`, or ignore it entirely on special attacks.
- **Hit chance separation**: let defense reduce damage while a separate stat controls whether the attack lands at all (dodge, parry, block). Splits defensive utility across two distinct mechanics. Some classic roguelikes go further and use armor only, or mostly, to avoid hits: in Brogue, armor lowers the chance of being hit and never reduces the damage of a hit. [Appendix 2](append-2.md) covers hit chance in detail.
- **Critical hits**: apply a multiplier to the damage after the base formula. Adds a high-damage outcome without changing the defense side of the formula.
- **Separate armor types**: use different defense values depending on damage source (physical, magical, elemental). Each source then has its own effective defense.

---

## Comparative Summary

| Formula | Clarity | Zero-damage risk | Scaling behavior | Main tuning knob | Best fit |
| --- | --- | --- | --- | --- | --- |
| Simple linear | Highest | High (needs a minimum) | Strong hard thresholds | Stat values themselves | Teaching and fully transparent combat |
| Fixed-`K` smoothed | Medium | Low | Smooth, tied to one global scale | `K` | Smooth mitigation with one tuning knob |
| Attacker-scaled | Lowest | Low | Smooth, relative to each attacker | Attack-to-defense ratios | Enemies across a wide power range |

---

## Choosing a Formula

Two questions drive the choice, and they matter in this order.

### First: is a zero-damage result acceptable?

The most important property is not the stat scale. It is whether the formula can drop to zero damage, and whether that fits the game you want.

Reaching zero is a structural property of subtraction, not a side effect of large numbers. The linear formula deals nothing whenever `target.defense >= attack`, and that happens with tiny values just as easily as with big ones: `attack = 1` against `target.defense = 1` already deals zero. The scale only changes how often you cross that threshold, not whether the threshold exists.

For most games this is the deciding factor. A fight where one side deals zero, or takes zero, usually stops being interesting: weak enemies become harmless, high-defense targets become walls, and the player has no reason to keep attacking. A level-1 fighter losing to a level-100 one is fair, but landing a hit for literally zero rarely feels good.

There are two ways to handle it:

- Keep the linear formula and add a [minimum damage](#minimum-damage) rule. This is the most common choice and works well with small, readable stats.
- Use a smoothed formula (2 or 3), where defense reduces damage by a fraction and never naturally reaches zero. Rounding can still turn a small result into zero, so a minimum damage rule is often layered on anyway.

Either way, deciding what zero means in your game comes before tuning any single number.

### Second: subtraction or a smooth curve?

This is a structural choice, and it is not really about stat scale. The same dungeon can run any of the three formulas at the same numbers; what changes is how defense behaves, not how big the values are.

For most games, the two smoothed formulas (2 and 3) are the better default:

- Defense never collapses to a hard zero threshold. It always does something, with diminishing returns.
- Damage changes gradually instead of flipping an enemy from dangerous to harmless after a single defense upgrade.
- Weak attackers stay at least slightly threatening, and high-defense targets never become fully immune.
- The attacker-scaled formula goes one step further and keeps defense meaningful relative to each attacker, which helps when enemies span a wide power range.

The linear formula is still a fair choice for many projects, mostly for what it teaches rather than how it plays:

- It is the easiest to read, debug, and explain: each point of defense blocks exactly one point of damage.
- It keeps numbers small and outcomes fully predictable.
- It pairs naturally with a [minimum damage](#minimum-damage) rule, which patches its main weakness.

So our recommendation is: prefer a smoothed formula whenever defense can grow over the course of the game, and use the linear one only when you can guarantee defense stays comfortably below attack, or you are willing to add a minimum damage rule to cover the gap.

The formula is part of the game's progression model. Revisit it whenever you change how combat is meant to feel, not only when the numbers grow. Balance problems often come not from individual values, but from a formula whose behavior no longer matches the game, most often a zero-damage gap where the design needed a guaranteed hit.

### What This Tutorial Uses

It helps to see the three formulas side by side with the numbers this tutorial actually uses. These are the base stats of the player and the main-path monsters (Parts 6 and 12):

| Actor | HP | Attack | Defense |
| --- | ---: | ---: | ---: |
| Player | `30` | `5` | `2` |
| Orc | `18` | `4` | `1` |
| Troll | `12` | `3` | `0` |
| Ogre | `30` | `6` | `1` |

Chain Mail (Part 13) adds `3` defense to the player. Level-ups (Part 11b) and weapons also change these values, and so can you: if you change a stat, the tables below change with it.

Each cell shows the damage per hit and, in parentheses, the number of hits needed to kill the target. Players do not feel damage per hit directly; they feel how many hits a fight takes. The fixed-`K` column uses `K = 10`.

| Matchup | Linear | Fixed-`K` (`K = 10`) | Attacker-scaled |
| --- | ---: | ---: | ---: |
| Player vs Orc | `4` (5) | `4.5` (4) | `4.2` (5) |
| Player vs Troll | `5` (3) | `5` (3) | `5` (3) |
| Player vs Ogre | `4` (8) | `4.5` (7) | `4.2` (8) |
| Orc vs Player | `2` (15) | `3.3` (9) | `2.7` (12) |
| Orc vs Player with Chain Mail | `0` (never) | `2.7` (12) | `1.8` (17) |
| Troll vs Player | `1` (30) | `2.5` (12) | `1.8` (17) |
| Troll vs Player with Chain Mail | `0` (never) | `2` (15) | `1.1` (27) |
| Ogre vs Player | `4` (8) | `5` (6) | `4.5` (7) |
| Ogre vs Player with Chain Mail | `1` (30) | `4` (8) | `3.3` (10) |

When the player attacks, the three formulas barely disagree: the hit counts differ by one at most. When monsters attack, the difference already shows at base stats. The player's `2` defense almost cancels a troll's `3` attack under the linear formula, so a troll needs 30 hits instead of 17.

But defense does grow in this tutorial: through level-ups (Part 11b) and through `defense_bonus` on armor (Part 13). The rows with Chain Mail show what happens then. With the linear formula, orcs and trolls can never hurt the player again, and an ogre needs 30 hits. The fight did not get harder; the subtraction simply reached zero, or came close to it.

That is why the tutorial uses the attacker-scaled formula (section 3). It keeps every monster dangerous, and armor still helps: Chain Mail makes an orc need 17 hits instead of 12. The fixed-`K` formula would also avoid the zero, but monsters range from a troll on floor 1 to an ogre deep in the dungeon. The attacker-scaled formula keeps defense meaningful against each of them, without a global `K` to tune.
