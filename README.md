# OutBreak

A single-player zombie FPS built with Blueprints in Unreal Engine 5.7. Start in CastleLand with a nine-round pistol, survive two waves and make it back to the menu.

**First release target** · Windows x64, mouse and keyboard, offline. The project uses the assets already here. No purchases or additional plugins are planned.

## First playtest

1. Open `Outbreak_Zombie_FPS.uproject` in UE 5.7. The startup level should be `MainMenu`. If the editor restores another level, open `Content/Maps/MainMenu`.
2. Press **Play** in the editor, then choose **Play Game** in the menu. Check that the HUD appears and you can look around in CastleLand.
3. Fire three rounds into a wall, reload, then let a zombie kill you. Choose **Retry** and check that you start on wave one with a full magazine again.

| Action | Input |
| --- | --- |
| Move and look | WASD and mouse |
| Shoot and aim | Left and right mouse buttons |
| Reload and jump | R and Space |
| Pause during development | P, then click Resume |

The pause key currently uses a debug binding. Replace it before testing a Shipping build.

## Where to work

| Starting point in Content | What to follow |
| --- | --- |
| `Maps/MainMenu` and `_Main/Widgets/MainMenu_W` | How the menu appears and Play Game opens the arena |
| `Maps/CastleLand` and `_Main/Blueprints/ZombieGamemode` | Player spawn, wave counts, crate locations and victory |
| `_Main/Blueprints/BP_FirstPersonCharacter` | Shots, damage, reloads, health and HUD updates |
| `_Main/Zombie/BP_Zombie` | Chasing, attacking and reporting a kill |
| `_Main/Blueprints/BP_PauseController` and `_Main/Widgets/PauseMenu_W` | Pausing, resuming and returning to the menu |

[Follow the first Blueprint lesson and Windows build checklist](Docs/FirstPlaytest.md). The checklist is a set of expected results. A packaged Windows run is still needed.

![Overhead diagram of CastleLand showing the player, both zombie spawns and all four crate positions](Docs/CastleLand.svg)
