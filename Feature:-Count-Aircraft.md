Counts the aircraft in each "block" in a flightplans.txt file and appends that count to the block "headline" (where headlines are "//Aircraft name" and blocks are separated by empty lines and a new headline). The number of empty lines required for block separation is configurable.

---

## Example
* **Old**:
  ```log
  //Aircraft Name 1
  AC#1,N12345,IFR,...
  AC#1,N12345,IFR,...
  AC#2,N12345,IFR,...
  AC#3,N12345,IFR,...

  //Aircraft Name 2
  AC#4,N12345,IFR,...
  ```
* **New**:
  ```log
  //Aircraft Name 1 [4]
  AC#1,N12345,IFR,...
  AC#1,N12345,IFR,...
  AC#2,N12345,IFR,...
  AC#3,N12345,IFR,...

  //Aircraft Name 2 [1]
  AC#4,N12345,IFR,...

---

## Settings

| Config option                                       | Description                                                                                                                                                                                                               | Type      | Default |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ------- |
| `fs-ai-tools.countAircraft._ShowInContextMenu`      | Adds the \"Count Aircraft\" command to the context menu when a `Flightplans….txt` file is open and text has been selected.                                                                                                 | `bool`    | `true`  |
| `fs-ai-tools.countAircraft.emptyLinesBetweenGroups` | A new group is recognized in the `Flightplans….txt` file after this number of empty lines. The count will then be written to the previous group and reset to 0 to count the new group's aircraft. Value must be positive. | `integer` | 1       |


