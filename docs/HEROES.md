# Hero roster

The catalog defines each hero's starting stats and skills. Names and skill titles below are English renderings of the Ukrainian game interface. [HeroCatalog](../src/Arena.Core/Catalog/HeroCatalog.cs) · [Gameplay](GAMEPLAY.md)

## Shared rules

Each hero has a basic single-target attack for 100% of their attack stat and one special skill. A special used in round one is available again in round three. Calculations round half values up, positive damage is at least 1, and healing caps at maximum health.

A shield absorbs damage until depleted. Reapplying a shield keeps the larger value. Weaken reduces damage on the next action by 25%, and empower increases it by 25%. They can cancel each other out. The next action consumes both effects, including an action that only provides support.

A critical hit doubles direct damage before rounding and shield absorption. Healing, shields, and periodic damage use their stated values. Poison reduces the target's direct damage by 20% and deals 6 damage at the end of two rounds, starting with the round in which it was applied. Reapplying it resets the duration to two ticks. Shields absorb poison damage, and Estelle can remove poison immediately.

One leader aura affects the whole squad for the entire fight. The tables show base stats before difficulty multipliers and auras.

## Playable heroes

| Hero | Role | Health / Attack | Crit | Special skill | Aura |
| --- | --- | --- | --- | --- | --- |
| Daran (Даран) | Duelist | 110 / 22 | 20% | **Decisive Strike** deals 180% attack, or 225% against a poisoned target. | +15% squad attack |
| Runa (Руна) | Area damage | 85 / 24 | 25% | **Rain of Arrows** deals 75% attack to every living enemy, rolling crit separately for each target. | — |
| Estelle (Естель) | Healer | 95 / 16 | 10% | **Living Light** heals for 200% attack and cleanses poison from an ally or Estelle herself. | — |
| Vesper (Веспер) | Poison | 90 / 19 | 15% | **Fade** deals 80% attack to one enemy and poisons them for two ticks. | — |
| Toren (Торен) | Defender | 140 / 14 | 10% | **Cover** shields an ally or Toren himself for 200% attack. | +20% squad health |

Vesper can set up Daran's special on the same target in the same round. Toren can shield a teammate already marked by an enemy intention, while Estelle can save her turn for healing or cleansing.

Runa's basic **Aimed Shot** has a 10% chance to stun. Stun consumes the target's next action. After skipping a turn this way, the target gains stun protection until it successfully acts.

## Enemies

| Hero | Role | Health / Attack | Crit | Special skill | Aura |
| --- | --- | --- | --- | --- | --- |
| Crusher (Крушник) | Single-target damage and control | 115 / 20 | 15% | **Rupture** deals 180% attack and has a 25% chance to stun. | +15% squad attack |
| Ashen Marksman (Попелястий стрілець) | Area damage | 80 / 22 | 20% | **Bolt Fan** deals 70% attack to all living opponents. | — |
| Reaper (Жнець) | Fighter | 90 / 20 | 15% | **Harvest** deals 120% attack and heals the Reaper for 60% of their attack stat. | — |
| Bone Doctor (Кістяний лікар) | Healer | 90 / 15 | 5% | **Stitch Up** heals an injured ally for 200% attack. | +20% squad health |
| Seal Keeper (Хранитель печаті) | Defender | 115 / 14 | 5% | **Seal** shields one ally for 200% attack. | — |
| Hexer (Гексер) | Weaken and control | 85 / 18 | 10% | **Drain** deals 70% attack, weakens the target, and has a 25% chance to stun. | — |
| Will Weaver (Ткач волі) | Empower | 95 / 16 | 10% | **Command** empowers an ally's next action. | +15% squad attack |

Crusher, Bone Doctor, and Will Weaver can lead enemy squads. Reaper's self-healing scales with attack, independently of how much health the target actually lost. [Portrait atlas](../src/Arena.Wpf/Assets/Portraits.png)

## Simulated matches

The core test suite plays 24 seeded matches per difficulty, alternating Daran–Vesper–Estelle, Toren–Runa–Vesper, and Daran–Runa–Estelle. The test player uses available special skills and gives Vesper the first action when she is in the squad. These results reflect that particular policy. [Simulation code](../tests/Arena.Core.Tests/BattleSimulationTests.cs)

| Difficulty | Wins | Losses | Round range |
| --- | --- | --- | --- |
| First Blood | 22 | 2 | 3–20 |
| Trial by Fire | 13 | 11 | 5–18 |
| Against All Odds | 9 | 15 | 4–13 |

An early simulation exposed a duel in which both defenders kept refreshing their shields. In a one-on-one duel the enemy shield specialist now plans a basic attack the next time it chooses a move.
