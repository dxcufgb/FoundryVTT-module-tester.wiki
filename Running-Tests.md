# Running Tests

Press the play button on a test, on a folder (everything in it) or at the top of the window (every test). The editor's **Run** button runs that window's version, saved or not. You can't run while recording ("Stop the recording first.") or while another test is running.

## What a run does

1. Builds the setup.
2. Replays each action, with every die showing what it showed in the recording. dnd5e rolls and activities take the answers their dialogs got (advantage, attack mode, critical, spell slot) without opening the dialogs. A module's own prompts are answered with the recorded button and form values, and a dialog the recording never saw is closed and noted.
3. Waits for each step to settle, then checks that step's [expected values](Expected-Values).
4. Tears everything down.

Replayed roll types: attack, damage, skill check, ability check, saving throw, tool check, concentration, death save.

Runs skip Dice So Nice's animations, so they're fast.

## When a step fails

By default (**Stop at the first failure**) the run stops right there and leaves everything as it was at that moment: the actors, the tokens on the test scene (shown) and the chat (the sidebar switches to it). The results window says where it stopped, links the test's actors, marks the remaining steps "not run" and offers **Tear down** for when you're done. A folder run stops there too.

Turn the setting off and every step runs, the setup is always torn down, and a folder run carries on. See [Settings](Settings).

## Results

The results window shows each test and step as passed, failed, error or skipped (configuration dialogs the replay answered directly), each failed check as "expected · got", and how long each step took. The summary reads "X passed · Y failed". The last result shows as a badge next to each test in the suite window.

## Good to know

- The replay puts its recorded dice in through Foundry's dice fulfillment, as the default method during a run. A method you picked for a die in **Configure Dice** still wins for that die, so leave dice on the default for tests.
- Modules that change workflows (midi-qol, automated reactions) are replayed as they are. Record and run with the same modules active.
