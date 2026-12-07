# API

For macro and module authors.

```js
const api = game.modules.get("dxcufgbs-module-tester").api;
api.open();                                                // the suite window (GM only)
const suite = await api.loadSuite("dxcufgbs-quest-log");   // {schema, module, revision, folders, tests}
await api.saveSuite("dxcufgbs-quest-log", suite);          // GM only; returns the saved copy (revision + 1)
api.openTest("dxcufgbs-quest-log", testId);                // a test in the editor (GM only)
const aliases = await api.buildSetup(test, "dxcufgbs-quest-log"); // {pc1: uuid, "pc1.shield": uuid, "pc1.token": uuid}
api.currentRun();                                          // the setup in the world now, or null
await api.teardown();                                      // delete everything it made
const result = await api.runTest(test, "dxcufgbs-quest-log");   // {status: "pass"|"fail"|"error", steps: […]}
const results = await api.runTests(suite.tests, "dxcufgbs-quest-log");
api.lastResults("dxcufgbs-quest-log");                     // {[testId]: {status, at, duration, failed}}
api.showData(actor);                                       // the JSON window for an actor (GM only)
```

- `loadSuite` gives an empty suite if the module has none yet. `saveSuite` throws when the file changed since the suite was loaded.
- `buildSetup` and `runTest` / `runTests` are GM only. One setup can be in the world at a time.
- `currentRun()` returns `{testName, testId, moduleId, created, aliases}` or `null`.
- A test result is `{testId, name, status, duration, steps: [{status, checks, …}]}`.

To run a whole suite from a macro or a browser-automation script:

```js
const api = game.modules.get("dxcufgbs-module-tester").api;
const s = await api.loadSuite(id);
(await api.runTests(s.tests, id)).every(r => r.status === "pass");
```

## Hooks

- `dxmtRunChanged(run|null)` after a setup is built or torn down
- `dxmtSuiteChanged(moduleId)` after a test is saved
- `dxmtRecordingChanged(recording|null)` while recording
- `dxmtTestRunChanged(run|null)` when a test run starts or ends
- `dxmtTestProgress(run, result)` after each replayed step
- `dxmtResultsChanged(moduleId)` after a run's results are stored

## Suite file

The file is `modules/<module-id>/tests/dxmt-suite.json`.

- `folders` are `{id, name, parent}` and `tests` are `{id, name, folder, setup, steps, expect}`. A `parent` or `folder` of `null` means the top level.
- A folder export is `{kind: "dxmt-folder", schema, folders, tests}`.
- A test's `setup.fixtures` holds one entry per actor: `{alias, type, name, source, overrides, items, spellSlots, effects, token}`. `source` is `{kind: "blank"}`, `{kind: "uuid", uuid, label}` or `{kind: "data", data, label}`.
- A test's `steps` are `{id, kind, op, …, changes}`. `kind` is `action`, `observation` or `checkpoint`, and `changes` is the recorded `{path: {from, to}}`. Each `op` is described at the top of `scripts/step-rules.js` in the repository.
- A test's `expect` is `{[stepId]: [{path, op, value}]}`, with `op` one of `eq ne gt gte lt lte contains matches exists absent`.

The suite file shape and the API names stay the same once released; the file's `schema` number is bumped and old files migrated instead.
