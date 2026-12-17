# CastleLand playtest

**Goal** · Finish one short game that someone can launch, lose, retry, win and quit without opening Unreal Editor. Keep the pistol, two waves and one arena until that works twice in a row.

## 1. Learn the game by trying to break it

Play from `MainMenu` first. The saved Blueprint defaults and logic at `fac44fed` give us predictions to check.

| Test | Expected result | First place to look if it fails |
| --- | --- | --- |
| Click Play Game | One player, one HUD and control of the camera | CastleLand → World Settings → GameMode Override should show `ZombieGamemode`. Check the Output Log for Blueprint errors. |
| Fire three shots, then press R once | Starting with 9 loaded and 30 in reserve, expect 6 and 30 after shooting, then 9 and 27 after reloading | Watch `CurrentAmmo`, `TotalAmmo` and `MaxClipSize` in the character Blueprint. Avoid crates during this test. |
| Press P, wait, then click Resume | The player takes no damage while paused. Control returns and the cursor disappears. | Trace the pause controller and the Resume button in `PauseMenu_W`. |
| Die and click Retry | Wave 1 starts again with 100 health and fresh ammo. The old HUD is gone. | Follow the death window in `MainWidget_w` into the new level. |
| Clear both waves | The targets are 4 then 8. Each kill reduces the count once. The final kill opens the win screen. | Compare live zombies in the Outliner with `ZombiesLeft`. If one is stuck, inspect navigation near both spawn points. |
| Exit to the menu and start again | No frozen simulation, duplicated HUD, or leftover counters | Check input mode, mouse cursor and pause state after travel. |

**Debugger exercise.** Open `Content/_Main/Blueprints/ZombieGamemode`. Search its graph for `ZombieKIlled`. Set a breakpoint on the event, play in the editor and kill one zombie. Select the running game mode in the debug object dropdown. Watch `ZombiesLeft` before and after the decrement. The first kill should take it from 4 to 3. Remove the breakpoint when done.

**Why nine rounds matter.** The pistol applies 50 base damage and a zombie starts with 100 health. If every hit deals full damage, four zombies need eight hits. One miss still fits in the first magazine. A second miss forces a reload. Try one run without reloading until the magazine is empty. Where did you move when the pistol ran dry? That spot is worth remembering when you tune cover and ammo placement.

## 2. Fix the fourth ammo crate

The saved `AmmoCrateLocations` array contains four vectors. In the `SpawnAmmo` graph, **Random Integer** uses 3 as its exclusive upper bound. That permits indices 0, 1 and 2. The fourth location, index 3, cannot be selected.

Before changing anything, predict what should happen if you add a fifth location. The goal is for the graph to adapt automatically.

1. In `ZombieGamemode`, find the **Spawn Ammo Crate** comment. Follow the location input of **SpawnActor BP Ammo Crate** back to the array lookup.
2. Drag from `AmmoCrateLocations` and add **Length**. Use **Length > 0** as the condition of a **Branch** after the `SpawnAmmo` event. Leave False without a spawn and preserve any unrelated work.
3. On True, add **Set ChosenCrateLocation**. Create this Vector variable by promoting the output of the existing array **Get**. Connect **Length** to the maximum input of **Random Integer** and keep its result connected to the array index. Use **Length** directly because the maximum is excluded.
4. Run **SpawnActor BP Ammo Crate** after the Set node. Feed the **stored vector** into its transform's Location pin. Preserve rotation, scale and the existing execution chain. Storing the result keeps one random choice for every use during that spawn.
5. Compile. Temporarily disconnect the random result and type `3` into the array index. Play in the editor and locate `BP_AmmoCrate` in the Outliner before collecting it. The requested location should be near X 27590, Y 24260, Z 5730. Check that the crate sits on reachable ground.
6. **Reconnect Random Integer**, compile and save. Check that a normal run spawns a crate and the Output Log has no out-of-bounds warning. Review the graph once more to make sure the forced index is gone.

One successful forced spawn proves placement. The wire from **Length** to **Random Integer** proves that index 3 is eligible in normal play. Those are two different tests.

[Random Integer semantics](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UKismetMathLibrary) · [Array Length](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Utilities/Array/Length)

## 3. Improve the opening encounter

![Plan view of CastleLand at the start of the playtest](CastleLand.svg)

At the saved start, both enemy spawn points are behind a player facing positive X. The diagram uses the map's player start and the game mode's spawn transforms. Dots mark selected mesh origins. Walls and terrain can block sightlines, so test the view in game.

1. In CastleLand, use **Default Player Start** for the Play spawn setting. Run twice without touching the mouse for the first few seconds. Note when you first see a zombie and whether you take damage before seeing one.
2. In the Outliner select **PlayerStart**. Record its rotation. Change only **Rotation Z (Yaw)** to about **140°**, facing the midpoint of the two spawns. Keep the location unchanged.
3. Repeat the test twice. Keep the angle that gives you a fair first decision. If both views show only a wall, restore the original rotation and look for a clearer sightline before changing enemy speed.

## 4. Test the Windows build

The menu opens CastleLand by name. The Game Default Map selects where the executable starts. The packaging map list asks Unreal to prepare both levels for the build. Pressing Play with a map already open can hide an error in either setting.

1. Save your work. In **Project Settings → Maps & Modes**, check that the Game Default Map is `MainMenu`. Under **Packaging**, search for **List of maps to include**. Check `/Game/Maps/MainMenu` and `/Game/Maps/CastleLand`.
2. In **Platforms → Package Project**, select **Windows** and the **Development** configuration. Choose an empty output folder outside the repository. If the action is greyed out, select the platform radio button first.
3. Close the editor. Launch the packaged executable and repeat section 1. Test **Quit Game** last. If anything fails, record the first failing step, what happened and the first relevant error in the Output Log or the Development build's log under `Saved/Logs`.
4. Before a Shipping build, replace the P **Debug Key** event in `BP_PauseController` with a Boolean `IA_Pause` mapped to P in `FirstPerson/Input/IMC_Default`. Connect **Started** to the existing pause check. Remove the debug event. Verify one pause per press, Resume, Restart and Exit to Main Menu in the packaged game.

[Windows packaging](https://dev.epicgames.com/documentation/unreal-engine/packaging-your-project) · [UE 5.7 platform selection](https://dev.epicgames.com/community/learning/knowledge-base/jZ85/psa-unreal-engine-5-7-0-cook-content-and-package-project-buttons-require-a-selected-platform) · [Debug key bindings](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/EnhancedInput/UEnhancedInputComponent/BindDebugKey)

## After the first complete run

Start with the first moment where a player felt lost or treated unfairly. Change one thing, replay the encounter and compare. A good next experiment is an audible warning before a zombie hits. Use the existing attack sounds and test whether a player can dodge in time. Keep new weapons and extra maps for later.
