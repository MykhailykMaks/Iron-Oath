# Iron Oath architecture

## Project boundaries

`Arena.Core` owns the game rules and state. `Arena.Wpf` turns UI input into commands and plays back the resulting events. The console test project drives the same core operations without opening a window. [Core](../src/Arena.Core) · [Desktop app](../src/Arena.Wpf) · [Tests](../tests/Arena.Core.Tests)

```mermaid
flowchart LR
    subgraph WPF["Arena.Wpf"]
        View["XAML views"] --> VM["MainViewModel"]
    end
    subgraph Core["Arena.Core"]
        Session["GameSession"] --> Encounter["EncounterGenerator"]
        Session --> Battle["Battle"]
        Facade["BattleFacade"] --> Battle
        Battle --> Planner["EnemyPlanner"]
        Battle --> History["BattleHistory"]
        Battle --> Events["BattleEvent stream"]
    end
    VM --> Session
    VM --> Facade
    Events --> VM
    Tests["Arena.Core.Tests"] --> Facade
```

## From the roster to an encounter

| Type | Responsibility |
| --- | --- |
| [HeroCatalog](../src/Arena.Core/Catalog/HeroCatalog.cs) | Defines the base stats, roles, auras, and skills of the twelve heroes. |
| [TeamDefinition](../src/Arena.Core/Teams/TeamDefinition.cs) | Holds a completed squad and its leader ID. `TeamBuilder` enforces three distinct heroes and a leader with an aura. |
| [EncounterDefinition](../src/Arena.Core/Encounters/EncounterDefinition.cs) | Holds the enemy lineup, leader, difficulty, and calculated starting stats. |
| [GameSession](../src/Arena.Core/Session/GameSession.cs) | Tracks the selected squad, current encounter, current attempt, and difficulty for the next new encounter. |
| [Battle and Combatant](../src/Arena.Core/Battles) | Hold the current round, phase, intentions, health, shields, statuses, and cooldowns. |

A player can change allies after losing and retry against exactly the same enemy setup. To support this, `GameSession` creates a fresh `Battle` from the existing `EncounterDefinition`. Shields, statuses, and used actions start fresh. A victory triggers a new encounter and the generator excludes the previous lineup regardless of hero order. Enemy base stats get difficulty multipliers first and the leader aura second. [Encounter generation](../src/Arena.Core/Encounters/EncounterGenerator.cs) · [Stat scaling](../src/Arena.Core/Encounters/CombatantFactory.cs)

Skills are defined as data. Vesper's **Fade** combines direct damage with poison, and Estelle's **Living Light** combines healing with cleansing. Both squads use the same effect handlers. A hero whose skills use existing effects only needs a catalog entry. A new effect type also needs a combat rule. [Skill definitions](../src/Arena.Core/Models/SkillDefinition.cs) · [Effect handling](../src/Arena.Core/Battles/Battle.cs)

## From input to animation

1. The player picks Vesper, **Fade**, and a target. `MainViewModel` calls `BattleFacade.UseSkill`.
2. The current phase decides whether to admit the action. The core validates the actor, ability, and target before spending the turn.
3. The core resolves the hit and appends events for the cast, damage, and poison. Each event captures the relevant target state at the time of the change.
4. `PlayEventsAsync` reveals the ability name, health change, and poison icon in order. The log reads the same events. Battle commands are disabled during playback, while the speed control stays available.

Keeping per-event state lets the UI show intermediate steps after the core has already resolved a complete action. Tests exercise the state transitions directly. [Facade](../src/Arena.Core/Battles/BattleFacade.cs) · [Event model](../src/Arena.Core/Battles/BattleEvent.cs) · [WPF playback](../src/Arena.Wpf/ViewModels/MainViewModel.Playback.cs)

## Enemy intentions and round flow

At the start of the round, `EnemyPlanner` creates an `EnemyIntent` for each living enemy. Its strategy considers role, skill availability, and valid targets. A healer looks for a wounded ally, for example, and single-target attacks on the highest difficulty give extra weight to support targets. [Enemy strategies](../src/Arena.Core/Strategies) · [Target scoring](../src/Arena.Core/Strategies/EnemyPlanning.cs)

During the enemy phase, the core advances the announced intentions one at a time. Invalid targets and stuns can cancel a queued action. After the enemy queue, poison ticks, then the battle either ends or starts the next round. [Phase states](../src/Arena.Core/States) · [Round flow](../src/Arena.Core/Battles/Battle.cs)

## Deterministic round rewind

At round start, `Battle` snapshots combatants, phase, queue position, intentions, events, and the random number generator state in a `BattleMemento`. `BattleHistory` keeps the current round's checkpoint. Restoring it also clears a victory or defeat if the player rewinds from the result screen. Repeating the same actions in the same order produces the same critical hit and stun rolls. [Snapshot](../src/Arena.Core/History/BattleMemento.cs) · [History](../src/Arena.Core/History/BattleHistory.cs) · [Determinism checks](../tests/Arena.Core.Tests/CriticalAndRoundTests.cs)

## Patterns and their roles

| Pattern | Purpose |
| --- | --- |
| **Builder** | [TeamBuilder](../src/Arena.Core/Teams/TeamBuilder.cs) builds one validated squad step by step. The draft screen and enemy generator share the same invariants. |
| **Facade** | [BattleFacade](../src/Arena.Core/Battles/BattleFacade.cs) exposes actions, target queries, enemy steps, and rewind to the UI. |
| **State** | [PlayerTurnState, EnemyTurnState, and FinishedState](../src/Arena.Core/States) govern which operations each battle phase accepts. |
| **Strategy** | [EnemyPlanner and IEnemyStrategy](../src/Arena.Core/Strategies) choose actions using separate rules for damage, support, and control roles. |
| **Memento** | [BattleMemento](../src/Arena.Core/History/BattleMemento.cs) captures enough battle context to restore the round and replay its random rolls. |
| **MVVM** | [MainViewModel](../src/Arena.Wpf/ViewModels/MainViewModel.cs) handles navigation, commands, and screen state. [XAML views](../src/Arena.Wpf/Views) bind to those properties and commands. |

## Verification

Run `test.cmd` from the repository root. The checks cover lineup validation, phase transitions, encounter retries, effects, and rewind. Across three difficulties, the simulation runs 72 seeded scenarios twice and compares final state and event sequences. [Test list](../tests/Arena.Core.Tests/Program.cs) · [Simulation code](../tests/Arena.Core.Tests/BattleSimulationTests.cs)
