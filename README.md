<div align="center">

# ![Iron Oath](docs/iron-oath-banner.png)

**3v3 turn-based tactics for Windows**

[**↓ Download for Windows x64**](https://github.com/MykhailykMaks/Iron-Oath/releases/download/v1.0.0/Iron-Oath-v1.0.0-win-x64.zip) · [Release notes](https://github.com/MykhailykMaks/Iron-Oath/releases/tag/v1.0.0)

<sub>Extract the ZIP and run <code>Arena.Tactics.exe</code>. .NET is included. Game interface in Ukrainian.</sub>

[Gameplay](#gameplay) · [Heroes](#heroes) · [Architecture](#architecture)

</div>

An enemy has your healer in its sights. Should Toren shield her or try to finish off the attacker? Each enemy card shows the next move and its target. Rewind the round and repeat your actions to get the same rolls, or change one decision and see how the fight plays out.

![Iron Oath arena with enemy intentions above the allied squad.](docs/screenshots/battle.png)

## Gameplay

- **Draft a squad.** Pick three of five heroes and choose a leader. Their attack or health aura lasts for the whole fight.
- **Counter the enemy's plans.** Enemy cards show the next ability and target. Choose the order of your heroes' actions, then watch the enemy squad resolve its moves. A stun or a defeated target can cancel a planned action.
- **Rewind, retry, or advance.** Rewind to the start of the round, retry the encounter after defeat, or face a new enemy lineup after victory.

| Squad selection | Victory |
| :---: | :---: |
| [![Hero draft and leader aura](docs/screenshots/team.png)](docs/screenshots/team.png) | [![Victory screen and next encounter](docs/screenshots/victory.png)](docs/screenshots/victory.png) |

<details>
<summary>Combat rules, difficulty, and controls</summary>

Each living hero gets one action per round. Special abilities have a one-round cooldown. Critical hits double direct damage. Shields absorb damage until depleted. Poison reduces the affected hero's direct damage by 20% and deals 6 damage at the end of each of its two rounds. Weaken and empower shift the next action's damage by 25%. Stun consumes the next action and grants protection until the hero successfully acts.

| Difficulty | Enemy health / attack | Target priority for single attacks |
| --- | --- | --- |
| First Blood | ×1 / ×1 | Lowest health |
| Trial by Fire | ×1.25 / ×1.15 | Lowest health plus shield |
| Against All Odds | ×1.5 / ×1.3 | Health plus shield, with extra weight for support targets |

Use **Apply** (`Застосувати`) for area abilities, **Rewind round** (`Повернути раунд`) to revisit a decision, and **Speed** (`Темп`) to switch between normal, double-speed, and instant playback. **F11** toggles fullscreen. **Esc** returns to windowed mode.

</details>

## Heroes

| Hero | What they do | Leader aura |
| --- | --- | --- |
| **Daran** | Hits harder against poisoned enemies. | +15% attack |
| **Runa** | Hits the entire enemy squad. Her basic shot can stun. | |
| **Estelle** | Heals allies and cleanses poison. | |
| **Vesper** | Poisons a target and sets up Daran's finishing strike. | |
| **Toren** | Shields an ally before a predicted hit. | +20% health |

Seven opponents fill the damage, defence, healing, and control roles. The encounter generator builds squads from Crusher, Ashen Marksman, Reaper, Bone Doctor, Seal Keeper, Hexer, and Will Weaver. [Full stats and abilities in the hero catalog](src/Arena.Core/Catalog/HeroCatalog.cs)

## Architecture

```mermaid
flowchart LR
    Wpf["Arena.Wpf · MVVM"] -->|Commands| Facade["BattleFacade"]
    Facade --> Battle["Battle engine"]
    Battle -->|Combat events| Wpf
    Session["GameSession"] -->|Creates attempts| Battle
    Battle -->|Round snapshots| History["BattleHistory"]
    Tests["Core tests"] --> Facade
```

Iron Oath uses C#, .NET 8, and WPF. [Arena.Core](src/Arena.Core) owns combat rules, encounter generation, and enemy strategies. [Arena.Wpf](src/Arena.Wpf) sends actions to the core, then plays back damage, healing, and status changes from the same typed events that feed the combat log. [Arena.Core.Tests](tests/Arena.Core.Tests) exercises those rules without opening WPF.

- **Retry without changing the encounter.** `GameSession` retains the enemy lineup and starting stats across defeats, then creates a fresh battle for each attempt.
- **Rewind with the same odds.** A round checkpoint stores combatants, enemy intentions, event history, and the random number generator state. Repeating the same actions reproduces the same rolls.
- **Patterns in use.** [Builder](src/Arena.Core/Teams/TeamBuilder.cs) validates squads, [Facade](src/Arena.Core/Battles/BattleFacade.cs) exposes combat actions, [State](src/Arena.Core/States) governs turn phases, [Strategy](src/Arena.Core/Strategies) picks enemy moves, and [Memento](src/Arena.Core/History/BattleMemento.cs) restores a round.

<details>
<summary>Build and test from source</summary>

Install the .NET 8 SDK on Windows and open [ArenaTactics.sln](ArenaTactics.sln), or run these commands from the repository root.

```powershell
.\run.cmd
dotnet build ArenaTactics.sln -c Release
.\test.cmd
```

The console suite runs 51 core checks, including 72 seeded match scenarios run twice to compare outcomes and combat events. [Simulation code](tests/Arena.Core.Tests/BattleSimulationTests.cs)

</details>
