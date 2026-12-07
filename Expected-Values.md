# Expected Values

In the Steps list, unfold a step's changed values and tick the ones the test should check after that step. Or press the check button on any step, checkpoints included, and enter your own. Expected values are checked after the step and everything it set off have settled.

## Paths

- **Into the test's actors:** `pc1.system.attributes.ac.value`, `pc1.statuses`, `pc1.items.shield.uses.spent`. Numeric segments index arrays.
- **Into the step's own record:** `step.rolls.0.total`, `step.answer.button`, `step.text` for chat.

Path fields autocomplete from the setup, the live actors when the setup is built, and everything the recording saw change.

## Anything else

Read when the test runs, after the step (the path field completes these too):

- `screen:<Window> <css selector>`: the text of the matching elements of an open window, one per line. For example `screen:SuiteApp .dxmt-folder .dxmt-name` contains `My folder`. You don't need to know the selector: click the crosshair next to the path, then click the element in its window (Escape cancels). The path then matches that kind of element in every row, and the check becomes "contains" the text it shows now; trim that text to the part you mean.
- `doc:<Type>[name=…].<path>`: any world document (Folder, JournalEntry, Item, Scene, ChatMessage…), found by a field. `doc:Folder[name=Notes]` exists.
- `setting:<module>.<key>.<path>` and `api:<module>.<path>`: a setting's value, a module API value.
- `js:<expression>`: a JavaScript expression (`await` allowed) that sees `game`, `actors` (alias → actor) and `step`.

## Checks

= , ≠, >, ≥, <, ≤, contains and doesn't contain (lists, text), matches (a regular expression; a broken one fails the check), exists, absent. Numbers compare as numbers, so "16" equals 16.

## The marks

Each expected value shows a tick or a cross for what the recording saw at that step, or **?** when the recording never saw that value change (and for the outside paths above). The run will check those.

Next: [Running Tests](Running-Tests).
