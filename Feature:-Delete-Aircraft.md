For any aircraft title found in `aircraft.txt` file (or selection), find corresponding `fltsim.x` entries in `aircraft.cfg` files and deletes them as well as the corresponding texture folders.

-- 

## Notes
* In order to find existing `aircraft.cfg` files, a parent aircraft directory path must be entered in `fs-ai-tools.deleteAircraft.aircraftDirectory`
* Only fully selected aircraft lines are evaluated (selection must include "AC#" or "//#", as well as the end quotes). Partly selected lines are ignored.
* There are four deletion confirmation settings (`fs-ai-tools.deleteAircraft.confirmDeletion`)
  * Each aircraft *[default]*: asks you to confirm the deletion of each aircraft in the queue
  * Each aircraft.cfg file: asks you to confirm the deletion for the entries of each aircraft.cfg file in the queue
  * Once: asks you to once confirm the deletion for all aircraft in the queue
  * None: you won't be asked for any confirmation
* aircraft.cfg files are renumbered sequentially after fltsim entries have been removed.

--

## Warning
* The folders deleted will not be moved to the recycle bin, but rather are deleted permanently. Proceed with caution (or use version control).

---

## Settings

| Config option                                   | Description                                                                                                                                           | Type     | Default |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------- |
| `fs-ai-tools.deleteAircraft._ShowInContextMenu` | Adds the \"Delete Aircraft\" command to the context menu when an `Aircraft….txt` file is open and some text has been selected.                        | `bool`   | `true`  |
| `fs-ai-tools.deleteAircraft.aircraftDirectory`  | Full path to the folder containing all AI aircraft folders. `aircraft.cfg` files within that directory as well as its subdirectories will be checked. | `string` | ``      |
| `fs-ai-tools.deleteAircraft.confirmDeletion`  | Defines if and how you're going to be asked to confirm the deletion of an aircraft.<br /><br />Options:<ul><li>Each aircraft *(Asks you to confirm the deletion of each aircraft in the queue)*</li><li>Each aircraft.cfg file *(Asks you to confirm the deletion for the entries of each aircraft.cfg file in the queue)*</li><li>Once *(Asks you to once confirm the deletion for all aircraft in the queue)*</li><li>None *(You won't be asked for any confirmation)*</li></ul> | `dropdown` | `Each aircraft`      |