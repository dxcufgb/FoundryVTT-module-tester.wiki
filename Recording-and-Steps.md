# Recording and Steps

## Recording

With a test's setup built, press **Record** in its editor and play the test. A recording bar shows the latest steps, with **Pause** / **Resume**, **Checkpoint** (an empty step to check values at) and **Stop**. Closing the bar stops the recording. The recorder listens to what happens, not to mouse positions.

**Actions**
- activity use (with the final usage settings, such as the spell slot)
- every dnd5e roll (type, advantage, every die result)
- targeting and token moves
- sheet edits, items added or removed, conditions switched
- **clicks on buttons in module windows**: any button with a `data-action`, named by the window's class, the action and, in a list, the row's label. Buttons on document sheets and in dialogs aren't recorded as clicks: their effects and answers are already steps.

**Observations**
- dialogs (with the button you pressed and the form's values)
- chat messages

After each burst of activity (an attack with its dialog, rolls and chat), the values of the test's actors that changed are stored on the burst's last step, such as `pc1.system.spells.spell1.value: 2 → 1`. Sheet edits made during an attack or spell count as its consequences, not as separate steps.

Stopping adds the steps to the editor, where **Save** keeps them. Chat messages and templates made while the setup is in the world are deleted with it on teardown.

## Editing steps

After recording (or without recording at all), the **Steps** list lets you:

- **edit** a step (pencil): its actor, item and activity (picked from the actor's items), targets, spell slot, roll type and skill / ability, token position, condition, the values a "Change values" step sets (paths autocomplete), a dialog's button, a chat message's speaker;
- **move** it up or down and **remove** it;
- **add** a step at the end: use an item or spell, roll, target, move a token, change values, condition on / off, remove an item, click a button in a window, answer a dialog, chat message appears, checkpoint, or **wait** (a pause in milliseconds);
- **Remove all steps** (after you confirm; nothing is saved until you press **Save**).

A new roll gets one d20 showing 10 (or random dice for damage). Use **+ die** to add dice with set results, and empty a die's box to remove it.

## Steering rolls

A recorded roll step shows its dice as boxes. Change them to decide what the replay rolls, for example a 2 on the d20 to force a miss. You can also:

- switch **Normal** / **Advantage** / **Disadvantage** (a second d20 appears; the dropped one is greyed);
- switch **Critical** on a damage roll (the dice double);
- tick **Random** to roll real dice there.

After an edit, the step's own expected values show "?" until the run decides them.

## Optimise

The **Optimise** button above the steps proposes clean-ups and lets you tick which to apply:

- **Fold configuration dialogs into their rolls**: the replay never opens roll or usage dialogs; attack mode and critical move onto the roll.
- **Merge consecutive value changes** on the same actor (the later values win).
- **Drop steps that change nothing**: repeated targeting, a token moved twice, unlabelled empty checkpoints, zero waits.
- **Remove setup no step uses**: never ticked for you, since an actor can matter just by being there (an aura, a passive feature).
- **Add expected values from what changed**: from what the recording saw change. HP, AC, slots, conditions and uses are ticked. If you changed the setup since you recorded, check them.

Checks on a removed step move to the step before it. **Apply the ticked changes** applies them, and **Undo** puts the test back until you save.

Next: [Expected Values](Expected-Values).
