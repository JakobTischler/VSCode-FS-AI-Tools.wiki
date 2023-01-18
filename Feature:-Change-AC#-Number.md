Changes the AC# of the selected `Aircraft_….txt` or `Flightplans_….txt` lines by a user specified amount.

## Example
* **Old**:
  ```log
  AC#11,450,"Aircraft 1"
  AC#11,450,"Aircraft 2"

  AC#35,450,"Aircraft 3"
  ```
* **New**, with change = 510:
  ```log
  AC#521,450,"Aircraft 1"
  AC#521,450,"Aircraft 2"

  AC#545,450,"Aircraft 3"
  ```
* **New**, with change = -5:
  ```log
  AC#6,450,"Aircraft 1"
  AC#6,450,"Aircraft 2"

  AC#30,450,"Aircraft 3"