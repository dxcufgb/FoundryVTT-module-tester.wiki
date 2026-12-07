# Dxcufgb's Module Tester

Test your Foundry modules by playing them. Record a test in a live world, set the values you expect at every step, and run it again whenever you change the code. Each run builds its own characters and NPCs from the test's setup, replays the recorded rolls and dialog answers, and cleans up afterwards. Tests are saved inside the module they test, so they go into its git repository with the code.

> Early development: setups, recording, expected values, running and optimising work end to end. The first release is still to come.

| | |
| --- | --- |
| **Foundry VTT** | v13 |
| **System** | any (dnd5e adds activities, spell slots and rolls) |
| **For** | GMs |
| **Latest release** | [Releases](https://github.com/dxcufgb/FoundryVTT-module-tester/releases/latest) |

## Start here

1. [Installation](Installation): install from the manifest URL.
2. [Suites and Tests](Suites-and-Tests): the **Module Tester** window, folders, export and import.
3. [Test Setups](Test-Setups): the actors, items, slots and tokens a test starts with.
4. [Recording and Steps](Recording-and-Steps): record what you do, then edit, optimise and steer the steps.
5. [Expected Values](Expected-Values): what a test checks after each step.
6. [Running Tests](Running-Tests): replay, results, and what happens when a step fails.
7. [Show Data](Show-Data): look at an actor's data as JSON.
8. [Settings](Settings): the one setting.

## For module authors

The [API](API) page covers `game.modules.get("dxcufgbs-module-tester").api`, the suite file and the hooks the module fires.

## Help

Something not working? See [Troubleshooting](Troubleshooting) or [open an issue](https://github.com/dxcufgb/FoundryVTT-module-tester/issues).
