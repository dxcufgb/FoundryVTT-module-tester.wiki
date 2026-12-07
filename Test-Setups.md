# Test Setups

Click a test to open its editor. The **Setup** section lists the actors the test starts with. Add a blank one with **Add PC** or **Add NPC**, or drag an actor in:

- from a **compendium**: it is read again on every run;
- from the **sidebar**: it is copied into the test, so the test never depends on a world document.

Dragging an actor onto an existing actor uses it as that actor's source. **Use a blank actor instead** goes back.

Each actor gets an **alias** (`pc1`, `npc1`; letters a-z, digits, `-` and `_`). Steps use aliases, never document ids, because every run creates new documents. Items get an alias too (`pc1.shield`), and a token is `pc1.token`.

## Per actor

- **Common values** (dnd5e): boxes for HP, max HP, temp HP, AC (sets a flat AC), exhaustion, CR (NPCs), walk / fly / swim / climb / burrow speed and the six ability scores. Blank leaves the actor's own value. A new blank PC or NPC starts with HP 10/10, temp HP 0, AC 12, exhaustion 0, walk 30, other speeds 0 and every ability 10. Dropping an actor onto it clears the defaults you haven't changed, so the dropped actor keeps its own stats. Actors dragged in start with no defaults.
- **Overrides**: a data path and a value, such as `system.abilities.dex.value` = `16`. Values can be numbers, `true`/`false` or text in quotes. Path fields complete as you type, like an IDE: each suggestion is the next segment (`sys` → `system.`, `system.ab` → `system.abilities.`), shown with its current value. Suggestions cover the actor's or item's data, every field of the system's schema, and a `flags.<module-id>.` entry for every active module. When nothing starts with what you typed, paths containing it are offered (`hp.te` → `system.attributes.hp.temp`). Picking a path shows its current value in the value field.
- **Items**: drag them onto the actor. Each has its own alias and overrides. Drop a class and override `system.levels` = `5` for a level 5 character.
- **Spell slots** (dnd5e): available and maximum per level, including **Pact** slots. Blank leaves it as the actor has it.
- **Conditions**: **Add a condition…**
- **Token**: **Place a token on the test scene at** a position (in squares).

## Build and tear down

- **Build setup** creates the actors in a "Module Tester (run)" folder, with their items, slots and conditions, and places tokens on a test scene.
- **Tear down** deletes everything the build made and goes back to the scene you were on.

Every document is recorded as it's created, so a build that fails halfway cleans up after itself, and the suite window offers teardown even after a reload. One setup can be in the world at a time: build another and you're told to tear the current one down first.

Next: [Recording and Steps](Recording-and-Steps).
