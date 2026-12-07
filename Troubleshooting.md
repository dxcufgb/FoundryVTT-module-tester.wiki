# Troubleshooting

**There is no Module Tester button.** It's in the sidebar's tab bar, just above the expand/collapse arrow, and only GMs see it.

**"The test suite file changed since it was opened".** Another GM or a `git pull` changed the file, so your change wasn't saved. The newest version is loaded now: make the change again. The same goes for "This test was changed somewhere else since you opened it": close the editor and open the test again.

**Saving fails.** Saving needs a GM with permission to upload files.

**"A test setup is already in the world. Tear it down first."** Only one setup can exist at a time. Use **Tear down** in the suite window or the results window; it works even after a reload.

**The run stopped and left actors in the world.** That is **Stop at the first failure**: look around, then press **Tear down**. Turn the setting off to always tear down. See [Settings](Settings).

**"Stop the recording first."** You can't run a test while recording. Stop the recording bar first.

**"Build this test's setup first".** Steps refer to the setup's actors, so build the setup before pressing **Record**.

**A dice roll isn't what the test says.** A die method chosen in **Configure Dice** wins over the replay for that die. Leave dice on the default for tests.

**A test passes by hand but fails in a run.** Record and run with the same modules active: modules that change workflows (midi-qol, automated reactions) are replayed as they are.

**Something else.** [Open an issue](https://github.com/dxcufgb/FoundryVTT-module-tester/issues) with your Foundry version, system, and what you did.
