# Appendix 2: Combat Effects

The base combat system from the tutorial resolves every hit in one step: `damage = (attack * attack) / (attack + target.defense)`. That is enough to build a playable game. Most games layer more effects on top: some attacks land harder, defenders can dodge or parry, certain weapons cut through armor, fire burns differently than a sword blow.

This appendix explains the most common effects, what they represent, how they are calculated, and what tends to go wrong with them. None of them are required. A good roguelike can be built with the base formula plus one or two additions. Add effects one at a time and test each before moving on.

!!! info "Before reading"
    These effects extend `Fighter.melee_attack()` in `game/entities/components/fighter.py`. [Appendix 1](append-1.md) already mentions critical hits and hit chance separation (dodge, parry, block) briefly in its "Other Adjustments" section. This appendix develops those ideas in full.

    Only melee attacks go through `melee_attack()`. The lightning scroll ([Part 11](part-11.md)) and the fireball scroll ([Part 12](part-12.md)) call `take_damage()` directly, and the arrows of [Part 27](part-27.md) use `Fighter.ranged_attack()`, so none of these effects apply to them. For arrows, copy the effect into `ranged_attack()` too, as Part 27 suggests for critical hits. If you want a fire resistance to protect against the fireball, apply it in that consumable too, or move the shared steps into one function that every damage source calls.

    The snippets roll with `dice.rng`, the generator from Part 7, Exercise 2, so a run stays reproducible from its seed.

!!! note "The snippets below are design sketches"
    Most attribute names used here, such as `accuracy`, `evasion`, `block_chance`, or `status_resistance`, are illustrative. They do not exist on the tutorial's `Fighter` yet; add the ones you need to your own components before using the code. The parry and counterattack section is the exception: it integrates concretely with the tutorial's API.

There is a lot of material in this appendix. You can read it in three passes:

- [**Individual effects**](#individual-effects): Critical hits, misses, dodge, parry, block, armor penetration, resistances, and status effects.
- [**Combining effects**](#combining-effects): Resolution order, independent rolls, and multiple attackers.
- [**Balance guidance**](#balance-guidance): Terminology, comparing effects, bad luck and player frustration, common problems, and where to start.

---

## Individual effects

### 1. Critical hit

A critical hit represents a strike that lands especially well: a precise blow to a weak spot, a lucky angle, or a moment of perfect timing. It deals more damage not because the attacker is stronger, but because this particular hit was more effective.

The most common approach is a probability check on the attacker's side, followed by a multiplier on the damage:

```python
if dice.rng.random() < attacker.critical_chance:
    damage = base_damage * attacker.critical_multiplier

else:
    damage = base_damage
```

A typical setup might be `critical_chance = 0.1` (10%) and `critical_multiplier = 2.0` (double damage). That means one in ten hits deals twice the normal damage, enough to feel meaningful without dominating every fight.

#### Variants

- **Attribute-dependent**: critical chance scales with dexterity, luck, or weapon skill. A specialized fighter lands critical hits more often than a generalist.
- **Guaranteed criticals**: some situations skip the probability check entirely. Common examples are attacking from behind (backstab), hitting a stunned enemy, or triggering a specific ability.
- **Criticals as effect triggers**: a critical hit can fire a secondary effect tied to a specific weapon or ability. A mace might have a small chance to stun on a critical; a poisoned blade might apply its venom with greater probability. This helps give each weapon its own character. One thing to watch: stacking extra damage and turn control into the same trigger tends to break balance faster than either effect alone.

#### Design note

Keep both values in check. A `critical_chance` above 0.25 or a `critical_multiplier` above 3.0 makes individual fights depend too much on luck. One unlucky string of enemy criticals can kill a player who believed they were safe.

The other side of this is that critical hits are exciting because they are **rare**. If every hit is critical, nothing feels special.

---

### 2. Miss and accuracy / evasion

An attack can fail not because the defender did anything, but because the attacker missed. The sword swung wide, or the arrow hit the wall.

```python
if dice.rng.random() < attacker.miss_chance:
    damage = 0.0  # miss
else:
    damage = base_damage
```

Many games split miss into two separate stats: `attacker.accuracy` and `defender.evasion`. The outcome is the same (the attack lands or it does not), but two stats give independent control over each side of the equation.

Several snippets from here on use a small `clamp` helper to keep a probability inside a range. Python has no built-in `clamp`, so define it once and assume it in the examples below:

```python
def clamp(value: float, minimum: float, maximum: float) -> float:
    return max(minimum, min(value, maximum))
```

```python
total = attacker.accuracy + defender.evasion
hit_chance = attacker.accuracy / total if total > 0 else 1.0
hit_chance = clamp(hit_chance, min_hit_chance, max_hit_chance)

if dice.rng.random() > hit_chance:
    damage = 0.0  # miss
else:
    damage = base_damage
```

---

### 3. Dodge

Dodging means the defender actively avoids the attack. They step aside, duck, or move out of the path of the blow.

The difference from miss matters mostly in context. When an attacker misses, something went wrong on their end. When a defender dodges, they did something right. Players notice this; it feels different to read "You dodge the blow!" versus "The orc misses!".

Dodge is usually calculated on the defender's side:

```python
if dice.rng.random() < defender.dodge_chance:
    damage = 0.0  # dodged
else:
    damage = base_damage
```

The attacker's accuracy appears here too, now as a penalty to the dodge chance rather than as part of a hit probability. In this version `evasion` and `accuracy` are probabilities (for example `0.2` and `0.05`), not the stat values of the previous section, where only their ratio mattered.

```python
dodge_chance = defender.evasion - attacker.accuracy
dodge_chance = clamp(dodge_chance, min_dodge_chance, max_dodge_chance)

if dice.rng.random() < dodge_chance:
    damage = 0.0  # dodged
else:
    damage = base_damage
```

The defender's evasion sets the base chance, and the attacker's accuracy can reduce it. Clamping keeps the probability in a reasonable range.

Evasion commonly scales with dexterity, agility or speed (even with luck if your game uses it). It can also depend on encumbrance: a character in heavy armor has a lower dodge chance than one in light armor. Small enemies may be harder to hit just because of their size.

!!! warning "Cap it"
    A dodge chance above 50% starts producing characters who are frustrating to fight. Something in the 5% to 30% range is enough to feel meaningful without making fights drag on.

#### Miss vs dodge

Both result in no damage, but the cause is different. In a miss, the attacker failed to connect. In a dodge, the defender acted to avoid the blow. The distinction matters for feedback text ("The orc misses!" versus "You dodge the blow!") and for how the mechanic maps to character stats.

Some games collapse both into a single hit probability and skip the distinction entirely. That is a valid simplification.

---

### 4. Parry

A parry is an active defensive technique: the defender uses their weapon, shield, or skill to redirect the incoming attack rather than simply getting out of the way.

Unlike dodge, parry usually means interfering with the attack directly. That is why parry works better against melee attacks than ranged ones, and why it often requires holding a big weapon or shield.

```python
def melee_attack(self, target: Actor, is_counterattack: bool = False) -> None:
    ...
    if not is_counterattack and dice.rng.random() < target.fighter.parry_chance:
        damage = 0.0
        target.fighter.can_counterattack = True
    else:
        damage = base_damage
```

The `is_counterattack` parameter tells `melee_attack` whether this strike is itself a counterattack. If it is, the parry check is skipped entirely, breaking the recursion chain. The `can_counterattack` flag is then free to mean exactly one thing: the defender has earned the right to strike back.

#### Design note: counterattack

If a successful parry grants a counterattack opportunity, parry becomes a defensive mechanic with offensive implications. That is a strong ability. A character who can parry every incoming attack and respond with a guaranteed hit (possibly with higher critical chance) becomes very difficult to fight.

In the tutorial's architecture, the natural place to resolve the counterattack is in `MeleeAction.perform()`, right after the attacker's strike resolves:

```python
entity.fighter.melee_attack(target)

if target.fighter.can_counterattack:
    target.fighter.can_counterattack = False
    target.fighter.melee_attack(entity, is_counterattack=True)
```

The flag is cleared before executing the counterattack. Passing `is_counterattack=True` ensures the counterattack cannot itself trigger a parry and another counterattack.

If you want the counterattack to have a higher critical chance, pass the bonus as an argument:

```python
def melee_attack(
        self,
        target: Actor,
        is_counterattack: bool = False,
        critical_bonus: float = 0.0,
) -> None:
    ...
    if dice.rng.random() < self.critical_chance + critical_bonus:
        ...
```

Then call `target.fighter.melee_attack(entity, is_counterattack=True, critical_bonus=0.2)`. You could also raise `critical_chance` on the component and restore it after the call, but it is easy to forget the restore, for example when you later add an early `return`. The argument changes nothing outside this one attack.

Limit parry if it grants counterattacks. Reasonable restrictions: one parry per turn, only against frontal melee attacks, only when holding a weapon, or a stamina cost per use.

---

### 5. Block

Blocking means taking the hit but reducing its force. A shield absorbs part of the blow, a large weapon deflects some of the energy, or the character braces and accepts less damage.

Unlike parry, block does not need to represent a precise, skillful response. That makes it easier to justify against multiple attackers or attacks from unexpected directions.

- **Probabilistic block with percentage reduction**:

    ```python
    if dice.rng.random() < defender.block_chance:
        damage = base_damage * (1.0 - defender.block_reduction)
    else:
        damage = base_damage
    ```

- **Fixed block value** (always active, no probability check):

    ```python
    damage = max(0.0, base_damage - defender.block_value)
    ```

    Every hit that lands loses a fixed amount. Simple and predictable.

- **Mixed approach**:

    ```python
    if dice.rng.random() < defender.block_chance:
        damage = max(0.0, base_damage - defender.block_value)
        damage = damage * (1.0 - defender.block_reduction)
    else:
        damage = base_damage
    ```

    Block is a natural fit for shield mechanics. It can degrade over time (each block costs durability or stamina), which naturally limits it without adding hard caps.

#### Dodge vs parry vs block

All three prevent or reduce damage, but through different mechanisms:

- **Dodge**: the defender avoids the attack entirely. No contact.
- **Parry**: the defender redirects the attack. Contact happens, but it is neutralized.
- **Block**: the defender absorbs the impact. Contact happens and damage is reduced, not zeroed.

The practical difference shows up in design constraints: dodge works at any range and from any direction, parry typically requires a weapon and a frontal stance, and block usually depends on equipment. So each one fits different characters and equipment.

---

### 6. Armor penetration

Armor penetration reduces how much of the defender's defense actually applies. A weapon with high penetration cuts through armor more effectively, dealing more damage against the same target than a normal attack would.

- **Flat penetration** subtracts a fixed amount from defense before calculating damage:

    ```python
    effective_defense = max(0.0, defender.defense - attacker.armor_penetration)
    ```

- **Percentage penetration** reduces defense by a ratio:

    ```python
    effective_defense = defender.defense * (1.0 - attacker.armor_penetration_ratio)
    ```

- **Mixed approach**:

    ```python
    effective_defense = defender.defense * (1.0 - attacker.armor_penetration_ratio)
    effective_defense = max(0.0, effective_defense - attacker.armor_penetration)
    ```

In all cases, `effective_defense` replaces `defender.defense` in the damage formula. The substitution works the same regardless of which formula you use, the tutorial's attacker-scaled default or the linear/fixed-`K` alternatives from Appendix 1.

Armor penetration lets you create meaningful differences between weapons, abilities, and classes. A mage's spell might ignore physical armor entirely; the tutorial's scrolls already do, because they call `take_damage()` directly. A rogue's dagger might have high penetration while a war hammer has none.

---

### 7. Damage resistance

Resistances reduce damage after it has been calculated, based on the type of damage. Fire, ice, poison, and physical are common categories, each with its own resistance value per defender.

```python
final_damage = base_damage * (1.0 - defender.fire_resistance)
```

A `fire_resistance` of `0.5` means the defender takes half fire damage. A value of `1.0` means full immunity. A negative value means vulnerability:

```python
fire_resistance = -0.25
final_damage = base_damage * (1.0 - fire_resistance)  # 25% more damage taken
```

Resistance applies after the base damage formula. Against a critical multiplier, the order does not change the result: both are multiplications, so `damage * 2.0 * 0.5` equals `damage * 0.5 * 2.0`. The order starts to matter when you mix resistance with a flat reduction, such as the fixed block value in the previous section, or with a cap. See [Attack resolution order](#9-attack-resolution-order).

Damage types create tactical variety. A fire-resistant troll does not simply have more HP; it requires a different approach. Keep resistance values limited and easy to understand. Full immunities are fine when they are rare and clearly communicated.

---

### 8. Status effects

Some attacks do not just deal damage. They also inflict a condition: poison that drains HP over several turns, a stun that skips the target's next action, a slow that makes the target act less often, a burn that ticks fire damage each round.

These are status effects, and they follow a common pattern:

```python
status_chance = attacker.status_chance * (1.0 - defender.status_resistance)
status_chance = clamp(status_chance, 0.0, 1.0)

if attack_hit and dice.rng.random() < status_chance:
    defender.apply_status(status_effect)
```

The application depends on whether the attack landed, the attacker's chance of inflicting the condition, and the defender's resistance to it.

Most status effects share four properties:

- **Application probability**: how likely the effect is to apply when the attack hits.
- **Duration**: how many turns the effect lasts.
- **Intensity**: how strong the effect is (how much damage per turn, how much slower the target acts).
- **Stack behavior**: what happens when the same effect is applied twice? It can restart the duration, add to the duration, add to the intensity, or do nothing.

You already built one status effect: the confusion of [Part 11](part-11.md). `ConfusedEnemy` replaces the target's AI, counts `turns_remaining` down each turn, and gives back `previous_ai` when the count reaches zero. That is duration and clean expiry, two of the four properties above.

A general system needs more: a component that holds several effects at once, ticks each of them every turn, and shows them in the UI. That is beyond the scope of this appendix, but confusion is a good model to start from.

---

## Combining effects

### 9. Attack resolution order

If you add several of these effects, the order in which you apply them matters. Different orders produce different results, and some orderings produce surprising math.

Whatever order you choose, keep it consistent. If the order differs between player attacks and enemy attacks, or changes between updates, you get unpredictable results that are difficult to debug.

#### Order changes the result

Take the critical multiplier as an example. Applied before defense, it multiplies the attacker's `attack`, and then defense reduces the result. Applied after defense, it multiplies only the damage that is left after the defense calculation.

With the tutorial's formula, the first order deals more damage. With the linear formula from Appendix 1 it does too: applied after defense, the multiplier also doubles the part that defense removed. With the fixed-`K` formula, both orders give exactly the same number: the multiplier only scales `attack`, and that formula is proportional to `attack`.

The general rule: steps that only multiply damage can go in any order. Order matters as soon as a step subtracts, clamps, or squares something.

Both orders are valid. A stronger critical hit feels more exciting; a weaker one is easier to control.

#### A suggested order

If you have no reason to prefer another order, this one is easy to reason about:

1. **Does the attack land?** Resolve miss, dodge, parry, and block with one roll (see the next section). A miss, dodge, or parry ends the attack here with no damage; a parry may also grant a counterattack.
2. **Armor penetration**: compute `effective_defense`.
3. **Base formula**, using `effective_defense`.
4. **Critical hit**: multiply the result. This is where Part 7 Exercise 2 already applies it.
5. **Block**: if the roll in step 1 was a block, apply the block reduction. A fixed block value, which applies to every hit, also goes here.
6. **Resistance**: reduce what is left according to the damage type.
7. **Minimum damage and caps** from Appendix 1, if you use them.
8. **Status effects**: roll for them only if the attack landed.

Each step works on the result of the previous one. Block comes before resistance because the shield stops part of the blow first, and the body resists only what gets through. Floors and caps come last so that no later step can push damage outside the range they guarantee.

---

### 10. Independent rolls vs single table

When several defensive effects are active at once (dodge, parry, block), there are two ways to resolve them: a series of independent rolls, or a single table roll.

**Independent rolls**:

```python
if dice.rng.random() < dodge_chance:
    result = "dodge"

elif dice.rng.random() < parry_chance:
    result = "parry"

elif dice.rng.random() < block_chance:
    result = "block"

else:
    result = "hit"
```

Easy to read and easy to write, but the real probabilities are not the ones you wrote. Each check only activates if all previous checks failed. The effective dodge chance is correct, but the effective parry chance is `parry_chance * (1 - dodge_chance)`, not `parry_chance`. The numbers on paper do not match what happens in play.

**Single table roll**:

```python
roll = dice.rng.random()

if roll < dodge_chance:
    result = "dodge"

elif roll < dodge_chance + parry_chance:
    result = "parry"

elif roll < dodge_chance + parry_chance + block_chance:
    result = "block"

else:
    result = "hit"
```

One roll, one outcome. The probabilities are exact as long as the total does not exceed 1.0. Easy to tune: you know exactly what fraction of attacks each outcome consumes.

Independent rolls are faster to prototype. Single table rolls are easier to balance. If your game has only one or two defensive effects, either works. With three or more, the single table approach will save you from probability surprises.

---

### 11. Multiple attackers

Most combat analysis focuses on a one-on-one fight. Roguelikes frequently put the player against several enemies at once.

This changes the math for defensive effects. A 60% chance to avoid one attack feels strong. Against three simultaneous attacks, the chance of avoiding all three is:

```python
chance_to_avoid_one_attack = 0.6
chance_to_avoid_all_three_attacks = 0.6 * 0.6 * 0.6  # = 0.216
```

That 60% individual probability becomes a 21.6% chance to avoid all three. The per-hit number looks fine; the cumulative result per turn does not.

#### How each defense behaves against multiple attackers

- **Dodge**: works as a passive probability against each attack individually, but cumulative failure rate climbs fast. It can also feel implausible if a character dodges five attacks from five different directions in a single turn. A per-turn penalty or cap keeps it believable.

- **Parry**: the most restrictive defense. It makes sense to limit parry to frontal melee attacks, attacks from visible enemies, or a maximum count per turn. If parry grants a counterattack (or raises the chance of one), limiting it against multiple attackers is especially important.

- **Block**: the most natural defense against several attackers. A shield absorbs part of each blow without requiring the precise timing that parry implies. It can degrade with each block (losing durability or stamina), adding a natural limit.

- **Miss**: no special handling needed. A miss is the attacker's failure, not a finite defensive resource.

#### Simple rules for limiting per-turn use

```python
if defender.parries_this_turn < defender.max_parries_per_turn:
    ...

if defender.blocks_this_turn < defender.max_blocks_per_turn:
    ...

dodge_chance = base_dodge_chance - attacks_received_this_turn * dodge_penalty_per_attack
...

block_reduction = max(0.0, base_block_reduction - blocks_this_turn * block_penalty_per_block)
...
```

Reset these per-turn counters when an actor begins its own turn. If you keep the tutorial's simple loop, reset each enemy's counters right before it acts, and reset the player's counters before accepting the next player action.

Or use a resource that depletes:

```python
if defender.stamina >= parry_stamina_cost:
    defender.stamina -= parry_stamina_cost
    # parry succeeds

else:
    pass  # cannot parry
```

!!! warning "Design rule"
    Active defenses that fully negate damage are much more dangerous to balance when they can trigger many times per turn. Block with partial reduction is safer than parry with full negation because partial reduction still allows some damage through.

For a simple roguelike: make dodge a passive probability, block a partial reduction, and parry a limited or special mechanic. That arrangement scales reasonably across one-on-one and multi-enemy situations.

> Against one enemy, evaluate dodge, parry, or block by its individual probability.
>
> Against several enemies, evaluate its cumulative effect per turn.

---

## Balance guidance

### 12. Terms to keep straight

These concepts are often confused, especially across different games and forums. For internal consistency, pick one meaning per term and use it everywhere.

| Term | Who causes it | What happens |
| --- | --- | --- |
| **Critical hit** | Attacker | Attack lands with extra force. Bonus damage. |
| **Armor penetration** | Attacker | Effective defense is reduced before damage calculation. |
| **Miss** | Attacker | Attack fails to connect. Defender did nothing special. |
| **Dodge** | Defender | Defender actively avoids the attack. No damage. |
| **Parry** | Defender | Defender redirects the attack. No damage, possible counterattack. |
| **Block** | Defender | Defender absorbs part of the impact. Reduced damage. |
| **Resistance** | Defender | Damage lands but is reduced by damage type. |
| **Immunity** | Defender | Damage or effect does not apply at all. |

---

### 13. Comparing effects: average and spread

Each effect in this appendix changes damage in its own way, so it is hard to tell which one is stronger. A simple way to compare them is the **average damage per attack**. Each effect becomes one multiplier:

| Effect | Multiplier on average damage | Example |
| --- | --- | --- |
| Critical hit | `1 + critical_chance * (critical_multiplier - 1)` | `0.1` and `2.0`: `x1.1` |
| Miss, dodge, or parry | `1 - chance` | `0.2`: `x0.8` |
| Block (percentage) | `1 - block_chance * block_reduction` | `0.3` and `0.5`: `x0.85` |
| Resistance | `1 - resistance` | `0.5`: `x0.5` |

A 10% critical hit with a `2.0` multiplier adds 10% to the average damage. A 20% dodge chance removes 20% of the damage the enemy deals. Now the two can be compared on the same scale.

The average is only half of the story. Take an attacker with `attack = 5.0` against an Orc (`defense = 1.0`, `hp = 18.0`). Each hit deals `25 / 6`, about `4.17` damage, so the Orc always dies on the fifth hit. Now compare two upgrades with the same average:

- **A weapon that adds 10% to every hit** (about `4.58` per hit): the Orc always dies on the fourth hit.
- **A 10% critical hit with a `2.0` multiplier**: the Orc dies on the third hit 2.8% of the time, on the fourth 31.6%, and on the fifth 65.6%. That is 4.6 hits on average.

Both upgrades add 10% damage per hit, but the steady one kills faster. A critical hit often lands when the Orc is already almost dead, and the extra damage is wasted. What counts is not damage per hit but **hits to kill**, and that number only changes in whole steps.

The second lesson is about spread. The steady weapon makes every fight the same. Compared with it, the critical hit makes a few fights shorter and most fights longer. On the player's side that feels exciting. On the enemy's side it is the unlucky streak from the [Critical hit](#1-critical-hit) section: most fights go as expected, and once in a while one ends much sooner than the average says.

You do not need to calculate these numbers by hand. A few lines of Python simulate thousands of fights:

```python
from collections import Counter
from random import random


def hits_to_kill(
        hp: float,
        damage: float,
        critical_chance: float,
        critical_multiplier: float,
) -> int:
    hits = 0
    while hp > 0.0:
        hit_damage = damage * critical_multiplier if random() < critical_chance else damage
        hp -= hit_damage
        hits += 1
    return hits


results = Counter(hits_to_kill(18.0, 25.0 / 6.0, 0.1, 2.0) for _ in range(100_000))
for hits, count in sorted(results.items()):
    print(f"{hits} hits: {count / 100_000:.1%}")
```

The output changes a little on each run, but it stays close to the numbers above. Change the arguments to test other effects before you add them to the game.

---

### 14. Bad luck and player frustration

Players do not feel probability the way the math describes it. A 90% hit chance that misses twice in a row feels broken, even though it happens once in every hundred pairs of attacks. A player who loses a character to that kind of streak may blame the game and stop playing.

Many games try to prevent this:

- **Bad luck protection**: each failure raises the chance of the next attempt, and a success resets it. Dota 2 does this for critical hits and bashes and calls it *pseudo-random distribution*. Long streaks become rare, but the growing chance also raises the average, so start below the rate you want. For a real 25%, set both `base_chance` and `step` to about 0.085.

    ```python
    chance = base_chance + failures_in_a_row * step
    if random() < chance:
        failures_in_a_row = 0
        # effect triggers
    else:
        failures_in_a_row += 1
    ```

- **Showing one number and rolling another**: several Fire Emblem games average two random numbers before they compare the result with the displayed hit chance. A displayed 80% hits about 92% of the time, and a displayed 20% about 8%. High chances are more reliable than they look, and low chances less so.
- **Hidden help on easier difficulties**: XCOM 2 players found values in the game's configuration files that quietly raise the chance of a shot after a miss, except on the hardest difficulty.

These techniques work, but they have a cost. Some players find them condescending: the game has decided that they cannot handle real randomness. Other players like hard games because the game is honest with them. When they lose, they want to know that it was their own decision or real bad luck, not a game that changed the rules behind their back. Roguelikes, with permadeath, attract many players of this second kind.

You can reduce frustration without hiding anything:

- Show the real odds, for example the hit chance before an attack.
- Reduce the spread instead of manipulating it: smaller multipliers, or frequent small effects instead of rare big ones (see the previous section).
- Make bad luck survivable: escape items, or a warning at low HP, so a streak hurts but does not end the run without warning.
- If you use bad luck protection, say so in the help screen, or make it an option.

Whatever you choose, apply the same rules to the player and to the enemies, or say clearly that you do not.

---

### 15. Common balance problems

**Avoidance too high**: Dodge, parry, or block probabilities above 40% to 50% start producing characters who feel unkillable. Always clamp probabilities and test against multiple attackers, not just one.

**Stacking defenses**: A character with high dodge, high parry, and high block may combine them into near-immunity even if each individual value seems reasonable. Check the combined result.

**Explosive criticals**: A `critical_chance` of 0.25 combined with a `critical_multiplier` of 3.0 raises the average damage by 50% (see [Comparing effects](#13-comparing-effects-average-and-spread)), and one hit in four deals triple damage. Fights then depend more on luck than on decisions. Keep the multiplier modest, or keep the chance low. Not both high at once.

**Full-negation block**: A block that reduces damage to zero on every trigger functions as free invincibility if it applies to every hit. Reserve full negation for rare or costly mechanics.

**Status effects that stop the player from playing**: A stun lasting five turns removes the player from the game for five turns. Keep durations short for effects that stop a character from acting (stun, sleep, paralysis), or give the player a way to end them early.

**Asymmetric frustration**: A mechanic that feels great when the player uses it often feels terrible when enemies use it against the player. Critical hits, stuns, and high dodge are especially prone to this. Either limit how often enemies access powerful effects, or give the player a real way to respond to them.

**Missing feedback**: A player who takes damage without knowing why cannot learn or adapt. Always communicate what happened: `miss`, `dodge`, `parry`, `block`, `critical hit`, `resisted`, `immune`. A short message in the log is enough.

---

### 16. Summary

| Effect | Triggered by | Typical result | Balance risk |
| --- | --- | --- | --- |
| Critical hit | Attacker | Bonus damage | Too explosive if chance or multiplier too high |
| Miss | Attacker | No damage | Frustrating if too frequent |
| Dodge | Defender | No damage | Near-immunity if uncapped |
| Parry | Defender | No damage, counterattack option | Unbeatable if unlimited |
| Block | Defender | Reduced damage | Free invincibility if it negates all damage and is unlimited |
| Armor penetration | Attacker | Defense partially ignored | Makes armor useless if unchecked |
| Resistance | Defender | Damage reduced by type | Immune enemies make whole damage types useless |
| Status effect | Attacker | Ongoing condition | Player cannot act if duration too long |

#### Where to start

The tutorial's combat works with just `damage = (attack * attack) / (attack + target.defense)`. The best first extension is a critical hit: one attribute, one multiplier, one probability check. It adds surprise without touching the defense side of the formula. You already built this in [Part 7](part-07.md) Exercise 2.

Next, consider dodge or block before parry. Both are simpler to balance than parry because neither grants offensive options. Save parry for a later addition, once the rest of the system feels stable.

Damage types and status effects interact with everything else. Introduce them last, test them carefully, and expect to rebalance numbers you thought were settled.
