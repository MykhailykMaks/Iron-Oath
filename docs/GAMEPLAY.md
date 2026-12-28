# Gameplay

You control a squad of three heroes. Defeat the last enemy to win. The battle ends in defeat if your squad falls.

## Draft a squad

Pick three of the five playable heroes and choose a leader with an aura. Daran grants **15% attack** to the squad and Toren grants **20% health**. If you draft both, choose which aura to use. The selected aura lasts for the whole fight, even if the leader falls. [Hero roster](HEROES.md)

## Play a round

1. Read the enemy cards. Each card shows the planned skill and its target. An area attack targets the entire opposing squad.
2. Select an ally, choose an ability, and click a highlighted target. Use **Apply** (`Застосувати`) to confirm an area attack. Each living hero has one action per round, and you choose the allied turn order.
3. Let the enemies carry out their announced moves. An enemy skips its action if it is stunned, has fallen, or has lost its target.
4. Poison deals damage at the end of the round, then new intentions appear. Special skills cool down for one full round. A special used in round one is ready again in round three.

If an enemy aims at Estelle, Toren can shield her before the hit. If Vesper and Daran are in your squad, use Vesper's poison first so Daran's **Decisive Strike** hits harder.

## Difficulty

| Difficulty | Enemy health / attack | Single-target attack priority |
| --- | --- | --- |
| First Blood | ×1 / ×1 | Lowest current health. |
| Trial by Fire | ×1.25 / ×1.15 | Lowest combined health and shield. |
| Against All Odds | ×1.5 / ×1.3 | The same health-plus-shield score, with extra priority for support heroes. |

Difficulty multipliers apply before the enemy leader's aura. Changing difficulty affects the next new encounter. [Difficulty profiles](../src/Arena.Core/Encounters/DifficultyProfile.cs)

## Rewind, retry, or continue

- **Rewind round** (`Повернути раунд`) restores the start of the current round, including intentions, shields, statuses, and cooldowns. Use it during your turn or from the result screen.
- **After a defeat**, retry with the same squad or draft another. The enemy lineup and its starting stats are preserved.
- **After a victory**, the arena draws a different squad from the pool of seven enemies.

The log below the arena records actions in order. **Speed** (`Темп`) switches between normal, double-speed, and instant playback. [How event playback and rewind work](ARCHITECTURE.md)
