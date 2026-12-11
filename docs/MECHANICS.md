# Ultima V game mechanics, as the code implements them

This document lists the rules of Ultima V: Warriors of Destiny (MS-DOS) as the decompiled
code in this repository computes them. It describes what the program does, which is not
always what the manual or a guide says. How the program works as software is in
[ENGINE.md](ENGINE.md).

## Conventions

- Every rule here was read from the source: `src/*.c`, `src/asm/*.ASM`, `src/ultima.c`'s
  tables and `tools/names.tsv`. **Nothing was checked in the running game**, and no doc in
  the repository says the game was played to test a rule.
- A citation names the file and the function, then the original module and offset, for
  example `combat.c` RollToHit (COMBAT 14d6). Offsets of ULTIMA are in the resident code;
  overlay offsets count from the start of the overlay file.
- **(inferred)** marks a conclusion the code does not state. **(outside knowledge)** marks a
  fact that does not come from the repository.
- Numbers are decimal unless written 0x.., except table indexes, which are hex as the source
  writes them.

### Random numbers

All randomness goes through `RandomRange` (`A2056.ASM`, ULTIMA 2092):

- `RandomRange(a, b)` gives a whole number from a to b, **both ends included**.
- `Random(n)` (ULTIMA 3aae) is `RandomRange(0, n)`: n+1 possible values, 0 to n.
- `Random1To30` (ULTIMA 3abe) is `Random(60) / 2`, with 0 changed to 1. Its odds are uneven:
  1 comes up 4 times in 61, 2 to 29 come up 2 times in 61 each, and 30 once in 61.

Several comments in the source read the upper bound as exclusive ("1 in 64" for
`Random(0x40)`). Where that changes a number, the number given here is the one the code
gives, and the comment is listed under "Open questions".

### Status letters

A party member's `status` byte is a letter: G good, P poisoned, S asleep, D dead, C charmed
(`macros.h`, `STATUS_LIST`). The party as a whole carries one spell status in `statusIcon`
(DS:587a), with a turn counter `protectTurns`:

| Value | Effect (where the code tests it) | Set by |
|---|---|---|
| P | +3 defence in `PlayerDefense` | In Sanct, 20 turns; the protection scroll, 100 turns |
| Q | time costs half; overworld and town monsters move every other turn (`mainoutb.c` MonstersTurn, `town2.c`) | Rel Tym, 30 turns |
| T | the clock, torches and light spells stand still; overworld and town monsters do not move; monsters have dexterity 1 in combat | An Tym, 10 turns (refused while a Shadowlord is among the actors); the negate-time scroll, 20 turns |
| C | (Quas An Wis) | 20 turns |
| N | (In An) | 10 turns; the negate-magic scroll, 20 turns |
| 0x0e, 0x1c | wearing the Amulet or the Crown, with a count of 0xff that never runs down | `cast.c`, Use on items 0x12 and 0x13 |

Only one value can be active, so a new one replaces the old one **(inferred)** from the
single byte. The counts are from `cast.c` (CastSpellCmd, AnTym, UseScroll) and `cast2.c`
SetSpellStatus (CAST2 08f8).

## At a glance

| Topic | Rule | Source |
|---|---|---|
| Time | a step outdoors costs 2 minutes, a turn in a town or dungeon 1 | `world.c` AdvanceTime |
| Calendar | 24 hours, 28 days a month, 13 months a year | AdvanceTime |
| Food | each able member eats 1 at 6:00, 12:00 and 18:00 | `party.c` EndTurn |
| Starving | 1 to 8 damage to each member, every hour with no food | EndTurn, DamageParty |
| Poison | 1 HP a turn; poisoned members die if they sleep at an inn | EndTurn; SHOPPES3 Rest |
| Level | 1 + the number of binary digits of experience / 100; max HP = 30 x level | OUTSUBS Apparition |
| To hit | hit if (defender stat - attacker stat + 30) / 2 is at most Random1To30 | COMBAT RollToHit |
| Damage | weapon: 1 to its attack; minus 1 to the defender's defence | COMBAT RollDamage |
| Prices | base x (200 - 3 x intelligence) / 100 | SHOPPES |
| Spells | circle = spell / 6 + 1; costs that many MP and needs that level | CAST CastSpellCmd |
| Death | everyone revived at Lord British's castle, experience cut by karma | BLCKTHRN Death |

## Time and light

### What an action costs

`AdvanceTime(minutes)` (`world.c`, ULTIMA 4f7c) is called with:

| Situation | Minutes | Source |
|---|---|---|
| a step on the overworld | 2 | MAINOUT loop |
| slow terrain ("Slow progress!", "Very slow!") | 2 or 4, with extra monster moves | `mainout.c` SlowTerrain (MAINOUT 03e0) |
| sailing with the HMS Cape plans | 1, monsters move every other turn | MAINOUT |
| a turn in a town | 1 | TOWN loop |
| a turn in a dungeon | 1 | DUNGEON loop |
| combat | 1 per 10 combatant turns | COMBAT |
| resting or camping | 5 per step of the rest loop | `cmds.c` HoleUpRest (CMDS 0000) |

Under status Q the minutes are halved (at least 1). Under status T the clock does not move
and torches and light spells do not run down.

### The calendar

- When the minutes pass 59, the hour goes up by one and `campHealWait` goes down by one.
- After hour 23 comes 0, and a new day. At each midnight the Shadowlords that still exist
  (`shadowlordTowns`, values below 0x80) each move to a random town from 1 to 8 that is not
  the current map and not taken by another Shadowlord.
- After day 28 comes day 1 of the next month. At the turn of the month the harvest days
  and the skull-key day are cleared, `fewerEnemies` is cleared, and every party member's
  `monthsAtInn` goes up by one, to at most 25.
- After month 13 comes month 1 and the year goes up.

`AdvanceTime` handles at most one hour change per call **(inferred)** from its single
`if (minute > 59)`; every caller passes small amounts.

### Light

`AdvanceTime` sets the light level when it is below 0x33:

| Condition | Light |
|---|---|
| map 0x19, the underworld, or hours before 5 or after 19 | 2 |
| hour 5 | rises through `lightSlope`, by tens of minutes |
| hour 19 | falls through `lightSlope` |
| otherwise | 0x32 |

A light spell keeps the light at 0x12 or more; a torch at 10 or more. In Lor gives 100
minutes of light and Vas Lor 255 (`cast2.c` SetLightTurns, CAST2 08ea). The clock strikes
the hour (12 at midnight, otherwise hours modulo 12).

## Food, poison and healing over time

`EndTurn` (`party.c`, ULTIMA 2ae8) runs at the end of every turn:

- Each member who is neither dead nor asleep counts as able. A poisoned able member loses
  1 HP. Sleeping members neither eat nor take poison damage.
- When the hour has changed since the last check: with no food, "Starving!" and every
  living member of the first six takes 1 to 8 damage (`DamageParty`, ULTIMA 2aa8). With
  food, at 6, 12 and 18 o'clock the food goes down by the number of able members.
- `turnCount` goes up, to at most 255.
- The party status count runs down; at 0 the status letter is cleared.
- The Ring of Regeneration (0x2c) gives each living wearer 1 HP with a chance of 1 in 8
  each turn (`world.c` RingRegeneration, ULTIMA 400c).

A member whose HP reaches 0 is dead (`DamagePlayer`, ULTIMA 2a52).

## Characters

### Creation

`CreateCharacter` (`font.c`, FONT 0b0a):

- The starting party and stats come from `INIT.GAM`.
- The gypsy asks seven questions, each between two virtues, as a knock-out: four, then
  two, then one. The winning virtue's bonuses are added to intelligence, dexterity and
  strength:

| Virtue | Int | Dex | Str |
|---|---|---|---|
| Honesty | 2 | 0 | 0 |
| Compassion | 0 | 2 | 0 |
| Valour | 0 | 0 | 2 |
| Justice | 1 | 1 | 0 |
| Sacrifice | 0 | 1 | 1 |
| Honor | 1 | 0 | 1 |
| Spirituality | 1 | 1 | 1 |
| Humility | 0 | 0 | 0 |

- Magic points are set to intelligence; strength to at least 20.
- The game writes `SAVED.GAM` and `SAVED.OOL` and sets `mapId` to 0x40.

The virtue order in that table is the order of `S_bb1c` in `font.c` and of `virtueNames`
in `ultima.c`.

### Importing from Ultima IV

`TransferFromU4` (INTRO 132a) reads `PARTY.SAV` and scales each stat with `ScaleU4Stat`
(INTRO 12ea): below 10 a stat stays; from 10 to 29 it becomes (stat - 9) / 2 + 10; from 30
up it becomes (stat - 30) / 4 + 20.

### Levels and the apparition

Experience does not raise the level by itself. It is checked when a living member is
visited by an apparition (`outsubsb.c` Apparition, OUTSUBS 0658):

- level = 1 + the number of times experience / 100 can be halved before reaching 0. So
  level 2 needs 100 experience, 3 needs 200, 4 needs 400, then 800, 1600, 3200 and 6400 for
  level 8.
- Every living member is healed to full and set to good.
- A member whose level changed gets max HP = 30 x level and +1 to strength, dexterity or
  intelligence at random (at most 30).
- Avatars and mages get MP equal to intelligence, bards half of it, for every member
  including the dead.

An apparition comes only after a successful camp or hole-up rest, with a chance of 25 in
100, and only when the rest mode has neither bit 0x02 nor bit 0x80 set
(`cmds.c` HoleUpRest). That those bits mark a dungeon or combat is **(inferred)**.

### Magic points

MP is never regained a little at a time. It is restored to its full value (intelligence,
or half for bards, nothing for fighters) by a successful rest, an inn, the apparition, the
healer's or a spell's resurrection, and death.

## Equipment

Values from the tables in `ultima.c` (`equipSlotKind`, `equipWeight`, `equipDefense`,
`weaponAttack`, `weaponRange`) and `shoppes.c` (`itemBasePrices`):

| # | Item | Slot | Weight | Defence | Attack | Range | Base price |
|---|---|---|---|---|---|---|---|
| 00 | Leather Helm | helm | 0 | 1 | 0 | 0 | 15 |
| 01 | Chain Coif | helm | 1 | 2 | 0 | 0 | 50 |
| 02 | Iron Helm | helm | 2 | 3 | 0 | 0 | 120 |
| 03 | Spiked Helm | helm | 3 | 3 | 4 | 0 | 150 |
| 04 | Small Shield | one hand | 2 | 2 | 0 | 0 | 40 |
| 05 | Large Shield | one hand | 3 | 3 | 0 | 0 | 70 |
| 06 | Spiked Shield | one hand | 4 | 3 | 6 | 0 | 120 |
| 07 | Magic Shield | one hand | 0 | 5 | 0 | 0 | 2000 |
| 08 | Jewel Shield | one hand | 0 | 0 | 0 | 0 | 0 |
| 09 | Cloth Armour | armour | 0 | 1 | 0 | 0 | 20 |
| 0a | Leather Armour | armour | 2 | 2 | 0 | 0 | 50 |
| 0b | Ring Mail | armour | 4 | 3 | 0 | 0 | 100 |
| 0c | Scale Mail | armour | 6 | 4 | 0 | 0 | 150 |
| 0d | Chain Mail | armour | 10 | 5 | 0 | 0 | 300 |
| 0e | Plate Mail | armour | 12 | 7 | 0 | 0 | 700 |
| 0f | Mystic Armour | armour | 0 | 10 | 0 | 0 | 0 |
| 10 | Dagger | one hand | 1 | 0 | 6 | 3 | 1 |
| 11 | Sling | two hands | 2 | 0 | 6 | 4 | 10 |
| 12 | Club | one hand | 3 | 0 | 8 | 0 | 5 |
| 13 | Flaming Oil | two hands | 2 | 0 | 8 | 4 | 5 |
| 14 | Main Gauche | one hand | 3 | 1 | 8 | 0 | 15 |
| 15 | Spear | one hand | 4 | 0 | 10 | 5 | 7 |
| 16 | Throwing Axe | one hand | 6 | 0 | 10 | 4 | 3 |
| 17 | Short Sword | one hand | 5 | 0 | 12 | 0 | 40 |
| 18 | Mace | one hand | 7 | 0 | 15 | 0 | 50 |
| 19 | Morning Star | one hand | 8 | 0 | 15 | 2 | 60 |
| 1a | Bow | two hands | 8 | 0 | 10 | 7 | 75 |
| 1b | Arrows | ammunition | 0 | 0 | 1 | 0 | 10 |
| 1c | Crossbow | two hands | 6 | 0 | 12 | 8 | 150 |
| 1d | Quarrels | ammunition | 0 | 0 | 1 | 0 | 15 |
| 1e | Long Sword | one hand | 9 | 0 | 15 | 0 | 70 |
| 1f | 2H Hammer | two hands | 16 | 0 | 20 | 0 | 85 |
| 20 | 2H Axe | two hands | 15 | 0 | 20 | 0 | 150 |
| 21 | 2H Sword | two hands | 13 | 0 | 20 | 0 | 200 |
| 22 | Halberd | two hands | 18 | 0 | 30 | 2 | 250 |
| 23 | Sword of Chaos | two hands | 0 | 0 | 99 | 0 | 0 |
| 24 | Magic Bow | two hands | 0 | 0 | 15 | 15 | 800 |
| 25 | Silver Sword | one hand | 8 | 0 | 12 | 0 | 250 |
| 26 | Magic Axe | one hand | 0 | 0 | 20 | 15 | 1000 |
| 27 | Glass Sword | one hand | 5 | 0 | 99 | 0 | 0 |
| 28 | Jeweled Sword | one hand | 0 | 0 | 1 | 0 | 0 |
| 29 | Mystic Sword | two hands | 0 | 1 | 30 | 0 | 0 |
| 2a | Ring of Invisibility | ring | 0 | 0 | 0 | 0 | 450 |
| 2b | Ring of Protection | ring | 0 | 2 | 0 | 0 | 500 |
| 2c | Ring of Regeneration | ring | 0 | 0 | 0 | 0 | 200 |
| 2d | Amulet of Turning | amulet | 0 | 0 | 0 | 0 | 900 |
| 2e | Spiked Collar | amulet | 0 | 2 | 0 | 0 | 240 |
| 2f | Ankh | amulet | 0 | 0 | 0 | 0 | 0 |

Item 2d's name is stored as "Amulet/Turning" in the source.

### Wearing things

`EquipOrRemove` (`zstats.c`, ZSTATS 0c5c):

- Armour cannot be changed during combat.
- A bow or crossbow needs its ammunition.
- The total weight of what a member wears must not be more than their strength
  ("Thou art not strong enough!").
- One helm, one suit of armour, one ring and one amulet; the hands take two one-handed
  items or one two-handed item.
- Putting on the Ring of Invisibility (0x2a) or the Ring of Regeneration (0x2c) makes it
  vanish with a chance of 1 in 16 ("Ring vanishes!").

### Which stat a weapon uses

`QueryStat` (`combat.c`, COMBAT 13e2) uses strength for a weapon whose `weaponMissile`
entry is 8 and dexterity otherwise. Entry 8 is set for the Spiked Helm (03), Spiked Shield
(06), Club (12), Mace (18) and 2H Hammer (1f). The line carries the comment
"TODO: offset? (+1?)", so the author was not sure the table is read at the right index.
A monster uses strength when its flag 0x80 is set and dexterity otherwise.

## Combat

### Setting up

`SetUpCombat` (`battle.c`, ULTIMA 6bc2):

- A fight that starts in a town (the saved map id 1 to 0x20) against anything but a guard
  (monster 0x0c) has one enemy.
- Otherwise the number of enemies is `RandomRange(1, max group)` from the monster table,
  except that a group size of 1, 8 or 16 is used as it is. More than 25 becomes 26.
- If `fewerEnemies` is set, the count is rolled a second time, `RandomRange(1, count)`.
- Some monsters bring a companion (`enemyCompanion`): each enemy after the first, up to
  place count / 4, has a chance of 1 in 9 (`Random(8) == 0`) of being the companion.
- The "*** CONFLICT ***" banner condition is always true; the source marks it as a bug.

### Turn order

A combatant's turn timer is 36 - dexterity. `EffectiveDex` (COMBAT 139a) returns 1 for a
monster while time is stopped (status T), for the Mimic (monster 0x1a), and for anyone
asleep.

### To hit

`RollToHit` (`combat.c`, COMBAT 14d6):

- With a weapon, the defender's dexterity is compared with the attacker's weapon stat (see
  above). With a spell, both use intelligence.
- chance = (defender's stat - attacker's stat + 30) / 2. The attack hits when chance is
  not more than `Random1To30()`.
- Always a hit: the Sword of Chaos (0x23), the Glass Sword (0x27), the Jeweled Sword (0x28),
  and the spell attacks numbered 0x2a to 0x31 and 0x33.

So equal stats give chance 15: a hit on a roll of 15 to 30, which is 31 times in 61 with
`Random1To30`'s odds (about 51 percent) **(inferred)** from the arithmetic.

### Damage

`RollDamage` (`combat.c`, COMBAT 12b0):

- A monster's attack is its Atk value from the table. A party member's is the weapon's
  attack: the Glass Sword shatters ("Thy sword hath shattered!") and does 99; bare hands do
  1; the Jeweled Sword does 0; any other weapon with attack above 1 does
  `RandomRange(1, attack)`.
- 99 is never reduced. Anything else is reduced by `RandomRange(1, defence)` when the
  defence is not 0.
- A monster's defence is its Def value. **A party member's defence is the `defense` byte of
  their saved record (`party[].defense`), not the sum of their armour.** No code in `src/`
  writes that byte, so its value comes from `INIT.GAM` or an imported party. See "Open
  questions".

`ApplyDamage` (COMBAT 1574):

- Undead monsters (flag 0x20) take half damage from anything but spells.
- Monsters with flag 0x08 take no damage.
- Killing a monster gives max HP / 4 + 1 experience.
- A killed monster leaves a chest when its treasure value is at least `Random1To30()`;
  the chest is trapped when the treasure value is above a second roll. Otherwise it leaves a
  corpse, unless it has the "no corpse" flag.
- A Gazer turns into an insect swarm; monsters with flag 0x10 split when hit.

### The armour total that is never used

`PlayerDefense` (`battle.c`, ULTIMA 6da8) adds up `equipDefense` over the six slots and
adds 3 under status P; on map 40 without Mystic Armour it returns 0. But:

- each slot test is `equips[n] > -1`, and the comment above it says this is always false
  in the DOS build (a `u8` compared with -1), so the sum stays 0 and only the +3 remains;
- its result is used only by `QueryStat(..., -4)`, which nothing calls, and by `Unequip`,
  which ignores it.

So the defence numbers in the equipment table do not affect combat through this routine.
Whether the Ring of Protection or armour act some other way was not found.

### Fleeing

`WoundLevel` (COMBAT 1a5c), for monsters only:

- below a quarter of max HP: always starts to flee;
- below half: flees when `Random(256)` is above 251, which is 5 chances in 257, about
  1 in 51 (the comment says "1 in 64");
- otherwise does not flee.

### Poison and specials

- A monster with a poison flag poisons on 3 hits in 4.
- `CombatPoison` (COMBAT 18ba) deals up to `Random(20)` damage to targets that are not good.
- Monster specials (teleport, vanish, summon, charm, steal, divide) are in `MonsterSpecial`
  (COMSUBS 00f4); the flag names come from `macros.h`.

### Monster table

From `D_13bc_enemyStats`, `enemyFlags` and `enemyRange` in `ultima.c`. The names are the
source's comments. "Max group" is the most that appear; "Treasure" decides chests.

| # | Monster | Str | Dex | Int | Def | Atk | HP | Max group | Treasure | Range | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | Mage | 10 | 15 | 20 | 0 | 15 | 10 | 3 | 20 | 7 | magic |
| 01 | Bard | 15 | 20 | 10 | 4 | 12 | 15 | 9 | 10 | 3 | 4000 |
| 02 | Fighter | 20 | 15 | 10 | 8 | 15 | 20 | 6 | 15 | 1 |  |
| 03 | Avatar | 25 | 25 | 25 | 7 | 30 | 20 | 1 | 25 | 1 |  |
| 04 | Villager | 12 | 12 | 12 | 0 | 6 | 8 | 1 | 10 | 1 |  |
| 05 | Merchant | 12 | 12 | 18 | 0 | 6 | 8 | 1 | 10 | 1 |  |
| 06 | Jester | 12 | 18 | 12 | 0 | 6 | 8 | 1 | 10 | 1 |  |
| 07 | Bard with banjo | 12 | 16 | 14 | 0 | 6 | 8 | 1 | 10 | 1 |  |
| 08 | ? | 12 | 12 | 12 | 0 | 0 | 5 | 1 | 0 | 1 |  |
| 09 | ? | 12 | 12 | 12 | 0 | 0 | 5 | 1 | 0 | 1 |  |
| 0a | Child | 8 | 8 | 8 | 0 | 0 | 5 | 1 | 0 | 1 |  |
| 0b | Beggar | 8 | 8 | 8 | 0 | 0 | 5 | 1 | 0 | 1 |  |
| 0c | Guard | 22 | 30 | 10 | 6 | 30 | 99 | 8 | 5 | 15 |  |
| 0d | Wanderer | 30 | 30 | 30 | 30 | 99 | 99 | 1 | 0 | 9 | magic, teleport, vanish, no_damage |
| 0e | Blackthorn | 30 | 30 | 30 | 30 | 30 | 99 | 1 | 0 | 9 | magic, teleport, vanish, disappear, summon, charm, no_damage |
| 0f | Lord British | 30 | 30 | 30 | 30 | 99 | 99 | 1 | 0 | 9 | magic, teleport, vanish, no_damage |
| 10 | Sea Horse | 17 | 20 | 20 | 2 | 10 | 30 | 3 | 0 | 5 | magic, 4000, no_corpse |
| 11 | Squid | 24 | 20 | 8 | 0 | 20 | 50 | 2 | 0 | 7 | 4000, poison_4, no_corpse |
| 12 | Sea Serpent | 17 | 17 | 8 | 2 | 30 | 70 | 1 | 0 | 9 | 4000, no_corpse |
| 13 | Shark | 20 | 17 | 5 | 0 | 8 | 22 | 10 | 0 | 1 | no_corpse |
| 14 | Giant Rat | 5 | 20 | 5 | 0 | 6 | 10 | 10 | 5 | 1 | poison_200, 100 |
| 15 | Bat | 5 | 30 | 5 | 0 | 6 | 5 | 16 | 0 | 1 | no_corpse |
| 16 | Giant Spider | 10 | 10 | 5 | 0 | 8 | 10 | 4 | 5 | 1 | poison_200, poison_4 |
| 17 | Ghost | 1 | 20 | 10 | 0 | 12 | 20 | 6 | 0 | 1 | disappear, undead, no_corpse |
| 18 | Slime | 6 | 6 | 2 | 0 | 4 | 10 | 16 | 0 | 1 | divide, no_corpse |
| 19 | Gremlin | 10 | 21 | 10 | 2 | 4 | 10 | 13 | 12 | 1 | steal |
| 1a | Mimic | 20 | 30 | 12 | 3 | 15 | 30 | 1 | 20 | 2 | poison_200, 80 |
| 1b | Reaper | 20 | 25 | 12 | 4 | 20 | 40 | 3 | 25 | 9 | magic, 80 |
| 1c | Gazer | 8 | 10 | 25 | 0 | 10 | 20 | 4 | 0 | 5 | magic, charm |
| 1d | Crawler | 17 | 15 | 12 | 0 | 15 | 35 | 4 | 0 | 1 |  |
| 1e | Gargoyle | 20 | 10 | 5 | 15 | 20 | 40 | 1 | 0 | 9 | 80, divide |
| 1f | Insect Swarm | 1 | 30 | 1 | 0 | 4 | 5 | 10 | 0 | 1 | no_corpse |
| 20 | Orc | 15 | 13 | 10 | 2 | 12 | 10 | 10 | 11 | 1 | 80 |
| 21 | Skeleton | 10 | 20 | 5 | 0 | 12 | 20 | 8 | 13 | 1 | undead |
| 22 | Python | 5 | 18 | 8 | 1 | 8 | 10 | 4 | 0 | 3 | poison_4 |
| 23 | Ettin | 20 | 15 | 12 | 3 | 15 | 30 | 6 | 17 | 5 | 4000, 80 |
| 24 | Headless | 19 | 12 | 8 | 2 | 12 | 20 | 8 | 12 | 1 | 80 |
| 25 | Wisp | 8 | 30 | 20 | 0 | 20 | 40 | 4 | 0 | 1 | teleport, charm, no_corpse |
| 26 | Daemon | 25 | 25 | 25 | 5 | 20 | 75 | 4 | 0 | 9 | magic, summon, charm, undead, no_corpse |
| 27 | Dragon | 30 | 25 | 25 | 10 | 30 | 99 | 2 | 30 | 9 | summon |
| 28 | Sand Trap | 25 | 25 | 5 | 10 | 30 | 80 | 1 | 25 | 1 |  |
| 29 | Troll | 18 | 17 | 9 | 4 | 15 | 15 | 4 | 15 | 5 | 4000 |
| 2a | (Empty) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |  |
| 2b | (Empty) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |  |
| 2c | Mongbat | 10 | 30 | 15 | 4 | 20 | 20 | 16 | 5 | 1 |  |
| 2d | Corpser | 17 | 10 | 8 | 0 | 15 | 40 | 4 | 0 | 1 |  |
| 2e | Rot Worm | 5 | 17 | 6 | 0 | 6 | 5 | 10 | 0 | 1 | poison_200, 100 |
| 2f | Shadow Lord | 25 | 30 | 30 | 10 | 30 | 99 | 1 | 0 | 9 | magic, teleport, vanish, disappear, poison_200, 100, charm, undead, no_corpse |

Flags shown as numbers (4000, 100, 80) have no name in `macros.h`. The comment above
`EnemyStats` in `structs.h` gives Prima's official guide as the reference for the field
meanings.

## Magic

### Casting

`CastSpellCmd` (`cast.c`, CAST 0dba), in order:

1. The player names the spell (`SelectSpell`, CAST2 00de).
2. circle = spell number / 6 + 1.
3. Where it may be cast, from `spellUsability`: bit 8 overworld, bit 4 town, bit 2
   dungeon, bit 1 combat. Otherwise "Not here!".
4. In map 0x12 without the crown, and in map 0x1d, every spell is "Absorbed!".
5. With no mixed spell of that kind: "None mixed!".
6. **One mixed spell is used up here, before the MP check.**
7. With MP below the circle: "M.P. too low!" and "Failed!"; the mixed spell is still gone.
8. Otherwise MP goes down by the circle. If the caster's level is below the circle, the MP
   and the spell are spent and the cast "Failed!".

### Mixing

`MixCmd` (`cmdsb.c`, CMDS 1ad8) checks the chosen reagents against the spell's mask:

| Bit | Reagent |
|---|---|
| 0x80 | Sulphurous Ash |
| 0x40 | Ginseng |
| 0x20 | Garlic |
| 0x10 | Spider Silk |
| 0x08 | Blood Moss |
| 0x04 | Black Pearl |
| 0x02 | Nightshade |
| 0x01 | Mandrake Root |

The reagents ticked are used up, times the amount mixed, before the recipe is checked. A
wrong mix springs a trap on the first active member (`SpringTrap`, ULTIMA 2fd0). Mixed
spells are capped at 99; reagents beyond that are wasted.

### Spell list

From `spellCodes`, `spellNames`, `spellUsability` and `spellReagents` in `ultima.c`. Names
are as stored (cut to fit). W overworld, T town, D dungeon, C combat.

| # | Circle | Code | Name | Where | Reagents |
|---|---|---|---|---|---|
| 0 | 1 | IL | In Lor | WTD- | Ash |
| 1 | 1 | GP | Grav Por | ---C | Ash, Pearl |
| 2 | 1 | AZ | An Zu | WTDC | Ginseng, Garlic |
| 3 | 1 | AN | An Nox | WTDC | Ginseng, Garlic |
| 4 | 1 | M | Mani | WTDC | Ginseng, Silk |
| 5 | 1 | AY | An Ylem | -T-C | Garlic, Moss |
| 6 | 2 | AS | An Sanct | WTDC | Ash, Moss |
| 7 | 2 | ACX | An Xen Cor | ---C | Ash, Garlic |
| 8 | 2 | HR | Rel Hur | W--- | Ash, Moss |
| 9 | 2 | IW | In Wis | W--- | Nightshade |
| 10 | 2 | KX | Kal Xen | ---C | Silk, Mandrake |
| 11 | 2 | IMX | In Xen Man | WTDC | Ginseng, Garlic, Mandrake |
| 12 | 3 | LV | Vas Lor | WTD- | Ash, Mandrake |
| 13 | 3 | FV | Vas Flam | ---C | Ash, Pearl |
| 14 | 3 | FGI | In Flam Gr | --DC | Ash, Silk, Pearl |
| 15 | 3 | GIN | In Nox Gr | --DC | Silk, Pearl, Nightshade |
| 16 | 3 | GIZ | In Zu Grav | --DC | Ginseng, Silk, Pearl |
| 17 | 3 | IP | In Por | W--C | Silk, Moss |
| 18 | 4 | AG | An Grav | --DC | Ash, Pearl |
| 19 | 4 | IS | In Sanct | WTDC | Ash, Ginseng, Garlic |
| 20 | 4 | GIS | In Sanct G | --DC | Silk, Pearl, Mandrake |
| 21 | 4 | PU | Uus Por | --D- | Silk, Moss |
| 22 | 4 | DP | Des Por | --D- | Silk, Moss |
| 23 | 4 | QW | Wis Quas | ---C | Silk, Nightshade |
| 24 | 5 | BIX | In Bet Xen | ---C | Ash, Silk, Moss |
| 25 | 5 | AEP | An Ex Por | -T-C | Ash, Garlic, Moss |
| 26 | 5 | EIP | In Ex Por | -T-C | Ash, Moss |
| 27 | 5 | MV | Vas Mani | WTDC | Ginseng, Silk, Mandrake |
| 28 | 5 | IZ | In Zu | ---C | Ginseng, Silk, Nightshade |
| 29 | 5 | RT | Rel Tym | WTDC | Ash, Moss, Mandrake |
| 30 | 6 | IPVY | In Vas P Y | ---C | Ash, Moss, Mandrake |
| 31 | 6 | AQW | Quas An Wi | ---C | Nightshade, Mandrake |
| 32 | 6 | AI | In An | WTDC | Ash, Garlic, Mandrake |
| 33 | 6 | AWY | Wis An Yle | WT-- | Ash, Mandrake |
| 34 | 6 | AEX | An Xen Ex | ---C | Silk, Pearl, Nightshade |
| 35 | 6 | BRX | Rel Xen Be | ---C | Ash, Silk, Nightshade, Mandrake |
| 36 | 7 | LS | Sanct Lo | ---C | Moss, Nightshade, Mandrake |
| 37 | 7 | CX | Xen Corp | ---C | Pearl, Nightshade |
| 38 | 7 | IQX | In Quas Xe | ---C | Ash, Ginseng, Silk, Moss, Mandrake |
| 39 | 7 | IQW | In Quas Wi | WTD- | Nightshade, Mandrake |
| 40 | 7 | HIN | In Nox Hur | ---C | Ash, Moss, Nightshade |
| 41 | 7 | CIQ | In Quas Co | ---C | Garlic, Nightshade, Mandrake |
| 42 | 8 | CIM | In Mani Co | WTD- | Ash, Ginseng, Garlic, Silk, Moss, Mandrake |
| 43 | 8 | CKX | Kal Xen Co | ---C | Garlic, Silk, Moss, Mandrake |
| 44 | 8 | CGIV | In Vas G C | ---C | Ash, Nightshade, Mandrake |
| 45 | 8 | FHI | In Flam Hu | ---C | Ash, Moss, Mandrake |
| 46 | 8 | PRV | Vas Rel Po | WTD- | Ash, Pearl, Mandrake |
| 47 | 8 | AT | An Tym | WTDC | Garlic, Moss, Mandrake |

`spellNames` holds a 49th name, "Frotz", which no spell number reaches.

### Potions

`UsePotion` (CAST 135a): with a chance of 1 in 16 the potion acts as sleep, and with
another 1 in 16 as a random kind. The kinds are 0 awaken, 1 heal, 2 cure, 3 poison,
4 sleep, 5 poof, 6 invisibility, 7 X-ray.

## Resting

### Camping and holing up

`HoleUpRest` (`cmds.c`, CMDS 0000) runs a loop of 5-minute steps until the wake hour:

- At each new hour there is a chance of 1 in 64 (`RandomRange(0, 0x3f) == 0`) of an ambush
  by one of eight monsters from `ambushEnemies`; the random generator is reseeded first.
  An ambush starts combat and ends the rest.
- A member on watch moves about at random.
- After the loop, if `campHealWait` has run out and the rest was longer than 5 hours:
  "Party rested!", and each living member who is not poisoned and not the watch gains
  1 to 63 HP (up to max) and has MP restored. Then the apparition may come (above), and
  `campHealWait` is set to 14 hours. Otherwise "No effect...".
- Sleepers wake up at the end.

### Inns

`Rest` (`shoppes3.c`, SHOPPES3 0072):

- A room costs `innRates[shop] x party size`, scaled by the talker's intelligence as in
  "Prices" below.
- The party sleeps until 6 o'clock. Living members get full HP and MP. **Poisoned members
  die in the night.**
- Leaving a member at the inn costs `innRates[shop] x 10` a month, scaled the same way,
  paid when they are picked up, for `monthsAtInn` months (at least 1, at most 25). A
  poisoned member who was left there is dead when picked up ("Thy friend has died, by the
  way.").

## Death

`Death` (`blckthrn.c`, BLCKTHRN 0910) when the whole party is dead:

- Lord British speaks a line from `KARMA.DAT` chosen by karma / 20.
- Every member is resurrected (`Resurrect`, CAST2 05e0) and healed to full.
- Resurrection, here and by spell or healer, cuts experience to karma percent when karma is
  below 98, and recomputes the level and max HP from it at once. A member can lose levels.
- Karma is raised to at least 75.
- The party wakes on map 0x11, level 1, at (10, 10), at 6 o'clock.
- Food is set to 63 if it was 0.

## The overworld

### Monsters appearing

`SpawnChance` (`mainout.c`, MAINOUT 0d8c) gives a number that must beat
`RandomRange(1, 30)` (`mainoutb.c`):

| Where | Chance |
|---|---|
| the underworld | 3 |
| tiles 0x20 to 0x26 | 0 |
| poison tiles and tiles 9 to 0x0f | 2 |
| elsewhere | 1 |

At night the chance goes up by 3, but the test is `hour >= 0x20 || hour < 5`. Hour 0x20 is
32, which never comes, so the bonus applies only from 0:00 to 4:59, not in the evening.

- Monster turns are skipped every other step on a horse or a magic carpet, and under Q.
- When the roll succeeds on water, a sea monster is chosen only if `RandomRange(0, 0x40)` is
  below 16 (16 in 65); on the surface over tile 1 it is a whirlpool 1 time in 8
  (`mainout.c` MonsterForTile, MAINOUT 0e4e).
- In the underworld an earthquake strikes with a chance of 1 in 256 and damages the party
  like starving (`mainout.c` CheckEarthquake, MAINOUT 0a60).

### Bridge trolls

`BridgeTrolls` (MAINOUT 1be8): after a step onto tile 0x6a or 0x6b (`mainout.c`), with the
party on foot, trolls appear 1 time in 8. Each member who is neither dead nor asleep sneaks
across in turn; the first whose dexterity is below `RandomRange(1, 30)` gets the party
caught. The toll is 99 - 3 x the strength of the first active member (`TrollToll`, MAINOUT
1b3e); refusing to pay means a fight.

### Ships

Holing up on a frigate repairs it (`commands.c` HoleUpCmd): the sails must be lowered;
five rounds of 5 minutes pass, with the monsters moving each round; then the hull gains 1 to
3 points, again and again until it is at least 10 (at most 99). A hull already at 10 or more
gains one roll of 1 to 3. `DamageVehicle` (MAINOUT 109e) and `PirateFire` (MAINOUT 1168)
wear it down.

## Dungeons

Each dungeon cell (`DUNGEON.DAT`, see ENGINE.md) has a kind in its high nibble:

| Kind | Meaning |
|---|---|
| 0x00 | passage |
| 0x1x | ladder up |
| 0x2x | ladder down |
| 0x3x | ladder up and down |
| 0x4x | chest |
| 0x5x | fountain: 50 cures, 51 heals, 52 poisons, others taste bad |
| 0x6x | trap: 61 pit, 62 bomb |
| 0x7x | open chest |
| 0x8x | field: 80 sleep, 81 poison, 82 fire, 83 electric |
| 0x9x | nothing |
| 0xAx, 0xEx, 0xFx | heavy door; 0xAx and 0xFx open a room ("Entering room...") |
| 0xBx, 0xDx | wall |

Bit 3 of a cell marks it as visited. From `dungeon.c` (DUNGEON 0000-0e2e) and its
comments:

- A sleep or poison field affects a member whose dexterity is not above
  `RandomRange(1, 30)`.
- A pit drops the party one level per pit cell, with `DamageParty` each time; from level 8
  the party leaves the dungeon (`FallThroughPit`, DUNGEON 0a4c).
- Sleeping monsters wake with a chance of 4 in 64 per step. A wandering monster is one of
  eight kinds.

## Towns and karma

### Prices

Most shops charge `base x (200 - 3 x intelligence) / 100`, the intelligence of the member
doing the talking (`shoppes.c`, `shoppes2.c`, `shoppe2b.c`, `shoppes3.c`). At
intelligence 33 the price is about the base; below it more, above it less.

- Selling gives `intelligence x base x 3 / 100 + 1` (`shoppes.c` SellItem, SHOPPES 0e76).
  Arrows and quarrels cannot be sold.
- The healer's prices (`curePrices`, `healPrices`, `raisePrices`) depend only on the town,
  not on intelligence, and are free on map 5 (`Healer`, SHOPPES 14f8).
- Fixed tables per shop: frigates 600, 753, 650, 700; skiffs 200, 175, 125, 100; horses
  100, 130, 160, 190; rations 25 food each; meals, reagents and provisions by shop.

### Karma

Karma is capped at 99. The changes found in the code:

| Act | Change | Source |
|---|---|---|
| attacking a person (actor tile below 0x80) | -5, and the guards are called | `town.c` AttackCmd (TOWN 09e6) |
| attacking someone in bed ("Murdered!") | another -5 | AttackCmd |
| a cannon shot that hits an actor | -5 (only when karma is above 5) | `cmds.c` FireCmd (CMDS 0aea) |
| opening a chest in a town | -2 | `sjog.c` OpenChest (SJOG 112c) |
| picking crops, eating at a table | -1 | `sjog.c` GetCmd (SJOG 18ce) |
| a fourth drink at the pub | -1, and drunk for 25 turns | `shoppes2.c` OrderDrink (SHOPPES2 01f4) |
| paying a beggar (talk code 0x85) | +1, +2 more if it empties the purse; only when `turnCount` is at least 100, which it resets | `talk.c` PayGold (TALK 05b6) |
| talk codes 0x89 and 0x8a | +1, -1 | `talk.c` ProcessChar |
| freeing a prisoner by jimmying | +2 | `sjog.c` JimmyCmd (SJOG 0d4a) |
| a gold offering at a shrine | +1 per 100 gold | `cast2.c` ShrineOfVirtue |
| completing a shrine quest | +3, and +3 more for Humility | ShrineOfVirtue |
| giving the mantra under interrogation | -5 | `blckthrn.c` Interrogation (BLCKTHRN 054a) |
| death | raised to at least 75 | Death |

### Shrines and the Codex

`ShrineOfVirtue` (`cast2.c`, called from `CastEffect`) finds the shrine by position; a
position that matches no shrine counts as Spirituality. The party must name the virtue and
give its mantra three times. Then, by the bits `questsDone` and `questsOrdained`:

| Done | Ordained | What happens |
|---|---|---|
| no | any | a quest is ordained |
| yes | no | a gold offering, +1 karma per 100 gold |
| yes | yes | "well done": the ordained bit is cleared, karma +3, and the Avatar gains |

The Avatar's gains (each +1, at most 30): Honesty int; Compassion dex; Valour str; Justice
int and dex; Sacrifice str and dex; Honor str and int; Spirituality all three; Humility
none but 3 more karma (`strengthGain`, `dexterityGain`, `intelligenceGain`).

At the Codex (`Codex`, CAST2 0d24) an ordained quest is marked done. To reach it, the
overworld cell (0xe9, 0xeb) lets the party pass only when some quest is ordained
("Pass, Seeker!", `mainout.c`).

### Talking

Merchants answer only in the right part of their schedule; the tribute collector wants the
password "IMPE". The script codes are listed in ENGINE.md, "Talk scripts".

## The end of the game

- The Shadowlords: a gem shard used at its own flame (the shard's position, map and level)
  destroys the Shadowlord standing one cell to the north, if that Shadowlord is the one the
  shard belongs to (`UseGemShard`, CAST 15b4: "cast it into the Flame of Truth", Love or
  Courage). The Shadowlord is then gone for good (`shadowlordTowns` set to 0xff).
- The ending: a living party member standing on a mirror in row 2 of a combat map sets the
  exit code 0x4d (`sjog.c`, near line 2161), and the end of that combat calls `EndgameMain`
  (ENDGAME 0648). In the throne room, answering Y with the sandalwood box in hand gives the
  good ending; otherwise Lord British says "I see..." and the game wanders on forever
  (`endgame.c`, comment above EndgameMain).
- `PrintCertificate` (ENDGAME 0326) prints the closing certificate.

## Changes since Ultima IV

What a player of Ultima IV finds different in Ultima V, read from both decompilations. "U4:"
points into the Ultima IV decompilation (repository u4-decompiled-port): a section of its
`docs/MECHANICS.md` or `docs/ENGINE.md`, or a file and function in its `SRC/`. "here:" points
into this repository. The character import is in "Importing from Ultima IV" above and is only
summarised here.

The changes most players notice first: a clock with day and night, one karma value in place of
eight virtues, townsfolk with daily schedules, a second world underground, new combat formulas,
48 spells in eight circles, and a new goal (the Shadowlords instead of the Codex). Each is below.

### World and travel

- **New: a clock.** Ultima IV has no calendar and no day or night, only a move counter (U4:
  MECHANICS.md 1.9). Here every action costs minutes, and days, 28-day months and 13-month years
  pass (here: `world.c` AdvanceTime). Outdoors it is dark before 5:00 and after 19:00 (here:
  "Light"); in Ultima IV light matters only in dungeons (U4: MECHANICS.md 1.4).
- **New: the underworld**, a second 256x256 map below Britannia, with earthquakes (here: ENGINE.md
  "The overworld", `mainout.c` CheckEarthquake). Ultima IV has one world map, `WORLD.MAP` (U4:
  ENGINE.md section 5).
- **Changed: moongates.** Ultima IV: eight fixed gates, the open one set by Trammel's phase, the
  exit by Felucca's, the moons moved by screen redraws and reset on every load (U4: MECHANICS.md
  1.5, `U4_MAP.C` CheckMoongate). Here a gate rises at night (20:00 to 4:59) only where a moonstone
  is buried and leads to the moonstone of Trammel's phase before noon, Felucca's after (here:
  `world.c` UpdateMoongates, EnterMoongate); the phases come from a table by day of the month
  (here: `world.c`, `moonPhases`).
- **Changed: sailing.** Ultima IV: a move under sail succeeds by wind and move counter (U4:
  MECHANICS.md 1.6, `U4_MAP.C` WindAllows; in Ultima IV Yell makes a horse gallop instead,
  `U4_EXPLO.C` CMD_Yell). Here Yell hoists and furls the sails, and running into land under sail
  is "COLLISION!" and damages the hull (here: `cmds2.c` YellCmd, `mainout.c`). Ultima IV's hull
  mends itself up to 50 (U4: MECHANICS.md 1.3); here the party holes up aboard (here:
  `commands.c` HoleUpCmd).
- **New: shipwrights and skiffs** (here: "Prices"). Ultima IV has no ship shop among its `SHP_*`
  routines and no skiff in its source (U4: `U4_SHOPS.C`), so ships come only from pirates
  **(inferred)**.
- **Gone: the balloon.** Ultima IV's drifts with the wind in real time (U4: MECHANICS.md 1.6,
  `U4_ANIM.C` DriftBalloon); here flying is a magic carpet, used with Use (here: `cast.c` UseCmd).
- **Changed: bridge trolls.** 1 time in 8 in both (U4: MECHANICS.md 1.7, `U4_EVT.C` TileEffects;
  here: `mainout.c` BridgeTrolls); Ultima IV always fights, here the party may sneak past on
  dexterity or pay a toll.

### Character creation and stats

- **Changed: eight virtues become one karma.** Ultima IV keeps eight values, 0 meaning partial
  Avatarhood (U4: MECHANICS.md 3.1, `U4_UTIL.C` karma_dec). Here one karma number, at most 99
  (here: "Karma").
- **Kept: the gypsy's seven knock-out questions** (U4: MECHANICS.md 4.2, `SRC-TITLE/TITLE_1.C` GypsyReading;
  here: `font.c` CreateCharacter). **Changed:** Ultima IV adds +5 to the virtue and +3 or +1 to
  stats for every choice; here only the winner's +2 or +1 bonuses are added.
- **Changed: classes.** Ultima IV has eight, each limited to some weapons and armour (U4:
  MECHANICS.md 4.5, `U4_LOCAT.C` ClassMasks). Here Avatar, Mage, Bard and Fighter, plus the Ultima
  IV letters for an imported character (here: `macros.h` CLASS_LIST, `intro2.c`
  ConvertU4Savegame); no class test was found in
  equipping (here: `zstats.c` EquipOrRemove) **(inferred)**.
- **Changed: scale.** Ultima IV: stats up to 50, max HP = 100 x level (U4: MECHANICS.md 4.1).
  Here: stats up to 30, max HP = 30 x level (here: "Levels and the apparition").
- **Changed: gaining a level.** Ultima IV: only at Lord British, +1 to +8 to each stat (U4:
  MECHANICS.md 4.4, `U4_LB.C` LB_LevelUp). Here: an apparition after a rest, 25 times in 100, +1
  to one stat (here: `outsubsb.c` Apparition). The experience steps (100, 200, 400 ... 6400) are
  **kept**.
- **Changed: MP.** Ultima IV regains 1 a turn (U4: MECHANICS.md 4.4, `U4_UTIL.C` MP_recover); here
  MP comes back only all at once, by a rest, an inn or the apparition (here: "Magic points").
- **Changed: the party.** Ultima IV: up to 8, joining needs the town's virtue at 40 and the Avatar's
  max HP at 100 x the new size (U4: MECHANICS.md 2.5, `U4_TALK.C` TLK_join). Here: up to 6 of a
  roster of 16, with no such test (here: `talk.c` Join). **New:** members can wait at an inn
  (here: "Inns").
- **New: the Ultima IV import** of the first character of `PARTY.SAV` (U4: ENGINE.md section 9;
  here: "Importing from Ultima IV", `intro2.c` ConvertU4Savegame). A character with all eight
  virtues at 0 becomes class Avatar.

### Combat

- **Changed: to hit.** Ultima IV: never a miss at DEX 40 or more, else a miss with chance
  (127 - DEX)/256; foes have no defence (U4: MECHANICS.md 5.4, `U4_COMBA.C` TryDamage). Here: the
  defender's dexterity against the attacker's stat on `Random1To30` (here: `combat.c` RollToHit).
- **Changed: damage.** Ultima IV: 0 to STR + weapon - 1 (U4: MECHANICS.md 5.4); here 1 to the
  weapon's attack, less 1 to the defence (here: `combat.c` RollDamage).
- **Changed: armour.** Ultima IV: the chance a foe's blow misses (U4: MECHANICS.md 5.5, `U4_AI.C`
  FoeMelee). Here a weight and a defence value, though the defence does not reach the damage roll
  as the code stands (here: "The armour total that is never used").
- **Changed: monsters.** Ultima IV gives each one number, base HP, which also sets its damage (U4:
  MECHANICS.md 5.5, 5.7, `U4_COMBC.C` MonsterMaxHP). Here str, dex, int, def, atk, HP, group size
  and treasure (here: "Monster table").
- **Changed: group size.** Ultima IV: 1 to min(8, 2 x party size) (U4: MECHANICS.md 5.2,
  `U4_COMBC.C` PlaceFoes). Here: up to the monster's maximum, at most 26 (here: `battle.c`
  SetUpCombat).
- **Changed: experience.** Ultima IV: base HP / 16 + 1 (U4: MECHANICS.md 4.4). Here: max HP / 4 + 1
  (here: `combat.c` ApplyDamage).
- **Changed: fleeing and turn order.** Ultima IV: foes flee below 24 HP, and the party acts before
  the foes (U4: MECHANICS.md 5.3, 5.6). Here foes flee below a quarter of max HP, and turns follow
  a timer of 36 - dexterity (here: `combat.c` WoundLevel, "Turn order").
- **New: monster specials.** Ultima IV has "no splitting, regeneration, invisibility or summoning"
  (U4: MECHANICS.md 5.6). Here monsters divide, summon, charm, steal, teleport and vanish, and the
  undead take half damage (here: `combat.c` ApplyDamage, `comsubs.c` MonsterSpecial).

### Magic

- **Changed: the spell list.** Ultima IV: 26 spells A to Z, MP 5 to 45 each (U4: MECHANICS.md
  5.10). Here: 48 spells in eight circles named in words of power, costing the circle in MP and
  failing below that level (here: "Spell list", `cast.c` CastSpellCmd). Ultima IV has no level or
  INT check (U4: MECHANICS.md 5.10).
- **Kept: the eight reagents, and the mixture spent before the MP check** (U4: MECHANICS.md 5.10,
  `U4_SPELL.C` CMD_Cast; here: "Casting"). **Changed:** a wrong mix loses the reagents in Ultima
  IV (U4: `U4_MIX.C` CMD_Mix) but springs a trap here (here: `cmdsb.c` MixCmd).
- **Kept: one party-wide effect at a time.** Ultima IV: J, N, P, Q, 10 rounds each (U4:
  MECHANICS.md 1.4). Here: P, Q, T, C, N with longer counts, and stopping time (An Tym) is
  **new** (here: "Status letters").
- **Changed: light.** Ultima IV's Light works only in dungeons, 100 turns (U4: MECHANICS.md 5.10);
  In Lor gives 100 minutes outside combat (here: `cast2.c` SetLightTurns).
- **New: potions and scrolls** (here: `cast.c` UsePotion, UseScroll); Ultima IV's source has
  neither (U4: `SRC/`).

### Items and economy

- **Changed: equipment.** Ultima IV: one weapon and one armour (U4: MECHANICS.md 4.1). Here: helm,
  armour, two hands, ring and amulet, their weight limited by strength (here: "Wearing things").
- **Changed: prices.** Ultima IV: fixed, selling gives half (U4: MECHANICS.md 5.4, `U4_SHOPS.C`
  WeaponShopSell). Here they follow the talker's intelligence both ways (here: "Prices").
- **Changed: inns.** Ultima IV cures poison, gives +100 to +198 HP and 1 MP (U4: MECHANICS.md 1.8,
  `U4_SHOPS.C` InnNight). Here full HP and MP, but poisoned members die (here: `shoppes3.c` Rest).
- **Changed: quest items.** Ultima IV: skull, bell, book, candle, key parts, horn, wheel, runes and
  stones (U4: MECHANICS.md 3.4). Here Use lists moonstones, carpets, skull keys, amulet, crown,
  sceptre, gem shards, spyglass, plans, sextant, watch and badge (here: `cast.c` UseCmd).

### NPCs and conversation

- **New: schedules.** Ultima IV townsfolk have a fixed movement type and no day or night (U4:
  MECHANICS.md 1.7, `U4_NPC.C` MoveTownNpcs). Here each NPC follows three entries by the hour
  (here: `npc.c` ActBySchedule), and a merchant trades only in the right one (here: "Talking").
- **Changed: talking.** Ultima IV knows nine fixed topics matched on four letters (U4: MECHANICS.md
  2.2, `U4_TALK.C` TalkToCitizen). Here a script holds any number of keywords, found anywhere in
  the typed line, with follow-up questions (here: `talk.c` AskInterest, FindLabelAnswer).
- **New: what talk can do.** Script codes raise or lower karma, call the guards and give items
  (here: ENGINE.md "Talk scripts"); an Ultima IV citizen changes only Humility and Compassion
  (U4: MECHANICS.md 3.2).
- **Gone: Hawkwind** (U4: MECHANICS.md 2.8); this source has none, and Ctrl-K shows the karma
  (here: ENGINE.md "Inside a mode loop").

### Dungeons

- **Kept: 8 levels of 8x8 cells**, the kind in the high nibble (U4: ENGINE.md section 5; here:
  "Dungeons").
- **Changed: hazards.** Ultima IV's traps hurt or put out the light (U4: MECHANICS.md 5.8); here a pit drops the
  party a level (here: `dungeon.c` FallThroughPit). Ultima IV's orbs and stone altars (U4:
  MECHANICS.md 3.4, 4.4) are **gone** from this game's cell kinds **(inferred)**.

### Time, food and rest

- **Changed: camping.** Ultima IV: once per 100 moves, +99 to +218 HP, ambush 1 in 8 (U4:
  MECHANICS.md 1.8, `U4_HOLE.C` CMD_HoleUp). Here: rest to the wake hour, ambush 1 in 64 an hour,
  1 to 63 HP after a rest of over 5 hours, 14 hours between (here: `cmds.c` HoleUpRest).
- **Changed: food.** Ultima IV: 1/100 per member per turn, the dead too; starving costs 2 HP a turn
  (U4: MECHANICS.md 1.3, `U4_UTIL.C` food_dec). Here: 1 per able member at 6:00, 12:00 and 18:00;
  starving costs 1 to 8 HP an hour (here: `party.c` EndTurn).

### Quest and ending

- **Changed: shrines.** Ultima IV: meditation cycles, elevation when the virtue is exactly 99 (U4:
  MECHANICS.md 3.3, `U4_SHRIN.C` EnterShrine). Here: the mantra three times, a quest ordained and
  completed at the Codex, rewarded with karma and stats (here: `cast2.c` ShrineOfVirtue, Codex).
- **Changed: the goal.** Ultima IV: eight elevations, the Abyss and the Codex's questions (U4:
  MECHANICS.md 3.5, `U4_END.C` EndGame). Here: gem shards destroy the Shadowlords, who move between
  towns each midnight, and the ending asks about the sandalwood box (here: `cast.c` UseGemShard,
  `endgame.c` EndgameMain).
- **New: capture at Blackthorn's palace**, where giving a mantra costs 5 karma (here:
  `blckthrn.c` Interrogation).
- **Changed: death.** Ultima IV: spare equipment lost, gold and food set to 200, experience kept
  (U4: MECHANICS.md 5.9, `U4_UTIL.C` PartyDeath). Here experience falls to karma percent when karma
  is below 98, and karma rises to 75 (here: `blckthrn.c` Death).

### Interface and commands

- **Changed: the letters** (U4: `U4_MAIN.C` main; here: `commands.c` ProcessCommand). D and W
  (Wear) are gone, L is Look instead of Locate, P is Push instead of Peer, V views a gem instead
  of Volume, and sound is Ctrl-S. Ultima IV's sextant is the Locate command (U4: `U4_LOCAT.C`
  CMD_Locate); here an item for Use.
- **Changed: saving.** Ultima IV's Quit refuses in towns, castles and shrines (U4: `U4_Q_N_V.C`
  CMD_Quit); here `SaveGame` checks no location (here: `cast2.c` SaveGame).
- **New: Ctrl-K shows karma.** Ultima IV shows the values only through a cheat (U4: ENGINE.md
  section 7, `U4_MAIN.C` CheatShowKarma).

## Open questions

1. **Armour does not reach the damage roll.** `RollDamage` subtracts
   `RandomRange(1, party[].defense)`, a saved-game byte that no code writes, while
   `PlayerDefense` sums the armour but its result is never used for damage
   (`combat.c` RollDamage; `battle.c` PlayerDefense). Either the byte is filled by data
   (`INIT.GAM`, the U4 import's raw copy) or armour has no effect. `structs.h` itself says
   "def? (read once, in COMBAT)".
2. **PlayerDefense's comparisons.** The source comment says `equips[n] > -1` is always false
   on DOS. That rests on MSC's handling of `u8` against -1; the matched bytes decide, and
   this document did not disassemble them.
3. **Fleeing odds.** `combat.c`, the comment before `WoundLevel` says "1 in 64"; the code
   gives 5 in 257.
4. **Night spawning.** `SpawnChance` tests `hour >= 0x20`; 0x14 (20) was probably meant
   **(inferred)**, which would put the night bonus at 20:00 to 4:59 to match the light rule
   (`world.c`, hours above 19).
5. **The mixed spell is lost before the MP check** (`cast.c` CastSpellCmd). It may be
   intended; the code does not say.
6. **`fewerEnemies`** would halve encounters (`SetUpCombat` rolls the count twice when it is
   set), but the code only ever clears it, each month (`AdvanceTime`). Nothing found sets it.
7. **Which stat a weapon uses.** `QueryStat`'s `weaponMissile[stat] == 8` carries
   "TODO: offset? (+1?)"; the list of strength weapons above may be shifted by one.
8. **`ScheduleSlot`** returns 1, not 3, for the fourth schedule time (`ANPC.ASM` header),
   so an NPC's fourth time of day may reuse the second schedule entry.
9. **Map names.** `mapNames` (DS:1e3a) is not indexed by `mapId` in an obvious way, so the
   maps named here by number (0x11 after death, 0x12 and 0x1d absorbing spells, 0x19
   always dark, 5 free healing, 40 needing Mystic Armour) are not given names.
10. **Level cap.** Experience is a signed 16-bit number; nothing seen caps it, and the level
    formula would give level 9 at 12800. Whether experience can get that high was not
    checked.
