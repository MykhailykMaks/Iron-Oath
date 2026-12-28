<div align="center">

# ![Iron Oath](docs/iron-oath-banner.png)

**3v3 turn-based tactics for Windows**

[**↓ Download for Windows x64**](https://github.com/MykhailykMaks/Iron-Oath/releases/download/v1.0.0/Iron-Oath-v1.0.0-win-x64.zip) · [Release notes](https://github.com/MykhailykMaks/Iron-Oath/releases/tag/v1.0.0)

<sub>Extract the ZIP and run <code>Arena.Tactics.exe</code>. .NET is included.</sub>

</div>

![Iron Oath arena with enemy intentions above the allied squad.](docs/screenshots/battle.png)

## Gameplay

- **Draft your squad.** Pick three heroes and a leader aura.
- **Read the enemy's plans.** See their skills and targets before committing your moves.
- **Rewind the round.** Try another play from the same checkpoint and random rolls.

| Squad selection | Victory |
| :---: | :---: |
| [![Hero draft and leader aura](docs/screenshots/team.png)](docs/screenshots/team.png) | [![Victory screen and next encounter](docs/screenshots/victory.png)](docs/screenshots/victory.png) |

[Gameplay guide](docs/GAMEPLAY.md) · [Hero roster](docs/HEROES.md) · [Architecture diagram](docs/ARCHITECTURE.md)

<sub>Game interface in Ukrainian.</sub>

<details>
<summary>Build and test from source</summary>

Iron Oath uses C#, .NET 8, and WPF with MVVM. With the .NET 8 SDK installed on Windows, open [ArenaTactics.sln](ArenaTactics.sln) or run these commands from the repository root.

```powershell
.\run.cmd
dotnet build ArenaTactics.sln -c Release
.\test.cmd
```

The console suite runs 51 core checks, including seeded battle replays.

</details>
