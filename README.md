# Iron Oath

**A single-player 3v3 turn-based tactics game for Windows.** Draft a squad, read the enemy's planned moves, and decide who to shield, disable, or take out before they act.

**C# · .NET 8 · WPF · MVVM**

[Download for Windows](https://github.com/MykhailykMaks/Iron-Oath/releases/latest) · [Gameplay](docs/GAMEPLAY.md) · [Architecture](docs/ARCHITECTURE.md) · [Hero roster](docs/HEROES.md)

![The Iron Oath arena showing enemy skill and target previews, the allied squad, and the battle log.](docs/screenshots/battle.png)

## Play on Windows

1. Download **`Iron-Oath-v1.0.0-win-x64.zip`** from the release's **Assets**. [GitHub Releases](https://github.com/MykhailykMaks/Iron-Oath/releases)
2. Extract the entire ZIP to a folder and open **`Arena.Tactics.exe`** inside it.

The portable build includes the .NET Desktop Runtime. It runs on 64-bit Windows without an installer, Visual Studio, or the .NET SDK. The game interface is in Ukrainian. **F11** toggles fullscreen and **Esc** returns to windowed mode.

## Gameplay

- **Draft three of five heroes.** Each hero has two abilities. Pick a leader whose aura boosts your squad's attack or health.
- **See enemy intentions before you act.** Read their skills and targets, then choose the order of your heroes' turns. Vesper can poison an enemy before Daran lands his stronger follow-up hit.
- **Play at three difficulty levels.** Difficulty changes enemy stats and target priorities. Retry the same encounter after a loss or face a different squad after a win.
- **Rewind the round.** Restore the opening checkpoint, including planned moves and random rolls, to test another play.

<details>
<summary>Squad selection and victory screens</summary>

![Squad selection showing hero stats, abilities, and the leader aura.](docs/screenshots/team.png)

![Victory screen with the option to enter the next battle.](docs/screenshots/victory.png)

</details>

## Architecture

| Project | Responsibility |
| --- | --- |
| [Arena.Core](src/Arena.Core) | Combat rules, encounter generation, enemy planning, and round checkpoints. |
| [Arena.Wpf](src/Arena.Wpf) | XAML screens, MVVM commands, the battle log, and event playback. |
| [Arena.Core.Tests](tests/Arena.Core.Tests) | Automated checks for combat rules, retries, and deterministic replay. |

The core produces typed events as combat resolves. WPF plays them in order at the selected speed, while tests run the same battle rules headlessly. The architecture guide traces an action from input to animation and explains how the game restores a round. [Architecture diagram and design decisions](docs/ARCHITECTURE.md)

## Build from source

Install the **.NET 8 SDK** on Windows and run these commands from the repository root.

```powershell
.\run.cmd
dotnet build ArenaTactics.sln -c Release
.\test.cmd
```

`run.cmd` launches the game. `test.cmd` runs 51 core checks, including 72 seeded match scenarios played twice to compare final state and battle events. The solution can also be opened in Visual Studio. [Solution](ArenaTactics.sln) · [Simulation code](tests/Arena.Core.Tests/BattleSimulationTests.cs)
