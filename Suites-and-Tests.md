# Suites and Tests

## Opening the suite window

GMs open it with the **Module Tester** button (vial icon) in the sidebar's tab bar, just above the expand/collapse arrow. Players don't get it: "Only a GM can use the Module Tester."

Pick the module you're testing at the top (**Module**). The window remembers it per browser.

## A suite per module

A module's tests live in one file, `modules/<module-id>/tests/dxmt-suite.json`, saved on every change. The file is written with sorted keys, so a git diff only shows real changes, and tests go into the tested module's repository with its code. Run results are never written there.

If the file changed since the window loaded it (another GM, or a `git pull`), the save is refused and the newest version is loaded instead: make your change again. Use **Reload from the file** to pull in the file by hand.

## The folder tree

- Add folders and tests anywhere with **New folder** and **New test**, and rename or delete them.
- Drag rows to move them: onto a folder, next to a test, or onto empty space for the top level.
- Deleting a folder deletes every folder and test inside it, after you confirm.
- Folders fold open and closed.
- Click a test (or **Open the test**) to open its editor. Each test has its own editor window.

## Export and import

**Export this folder** or **Export every test** saves a JSON file. **Import a folder here** reads one into any folder of any module's suite. Imported tests get new ids, so importing the same file twice gives two copies.

## Next

[Test Setups](Test-Setups) define what a test starts with.
