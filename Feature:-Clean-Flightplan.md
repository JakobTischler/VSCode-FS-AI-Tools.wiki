*All changes are configurable.*

* Add leading zeroes to flightnumbers so they have 4 digits (`12` ➞ `0012`)
* Add leading zeroes to flight levels so they have 3 digits (`70` ➞ `070`)
* Add `@` to arrival times (`3/14:31` ➞ `@3/14:31`)
* Remove seconds from flight times (`hh:mm:ss` ➞ `hh:mm`)
* Convert the flightplan to uppercase
* Randomize the flight percentages to between configurable min and max values
* Change definable airport codes to new ones
* Add or remove spaces after `//`

---

## Settings

| Config option                                            | Description                                                                                      | Type   | Default |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------ | ------- |
| `fs-ai-tools.cleanFlightplan._ShowInContextMenu`         | Adds the "Clean Flightplan" command to the context menu when a `Flightplans….txt` file is open. | `bool` | `true`  |
| `fs-ai-tools.cleanFlightplan.leadingZeroesFlightnumbers` | Pads the flightnumbers to 4 digits with zeroes (e.g. `12` becomes `0012`).                       | `bool` | `true`  |
| `fs-ai-tools.cleanFlightplan.leadingZeroesFlightLevels` | Pads the flight levels to 3 digits with zeroes (e.g. `70` becomes `070`).                       | `bool` | `true`  |
| `fs-ai-tools.cleanFlightplan.addAtToArrivalTimes` | Adds `@` to arrival times (e.g. `12:34` becomes `@12:34`).                       | `bool` | `true`  |
| `fs-ai-tools.cleanFlightplan.removeSeconds` | Removes seconds from arrival and departure times (e.g. `12:34:56` becomes `12:34`).                       | `bool` | `true`  |
| `fs-ai-tools.cleanFlightplan.randomPercentages` | "Randomizes the flightplans' percentages to values between the `min` and `max` set.                       | `bool` | `true`  |
| `fs-ai-tools.cleanFlightplan.randomPercentagesMin` | If *`fs-ai-tools.cleanFlightplan.randomPercentages`* is activated, this will be the min value. Value must be between 1 and 100 (inclusive).                       | `integer` | `1`  |
| `fs-ai-tools.cleanFlightplan.randomPercentagesMax` | If *`fs-ai-tools.cleanFlightplan.randomPercentages`* is activated, this will be the max value. Value must be between 1 and 100 (inclusive).                       | `integer` | `1`  |
| `fs-ai-tools.cleanFlightplan.uppercase` | Transforms the flightplan to uppercase.                       | `bool` | `true`  |
| `fs-ai-tools.cleanFlightplan.changeAirports` | Changes each occurrence of the old airport code to the new one.<br />* Format: `OldICAO:NewICAO`.<br />* Leave empty for no airport changes.           | `string array` | `["FAJS:FAOR", "FLND:FLSK", "FWLI:FWKI", "GQNO:GQNN", "HSNL:HSNN", "KDRU:M26", "KNXP:NXP", "LYPR:BKPR", "ORBS:ORBI", "UA0F:UASS", "UGEE:UDYZ", "UTSK:UTSL", "VOBG:VOBL", "WIIP:WIHP", "WIKM:WIOM", "WRRR:WADD", "WRSJ:WARR", "WRSQ:WARQ"]`  |
| `fs-ai-tools.cleanFlightplan.adjustComments` | Changes the number of spaces after a comment double-slash.<br /><br />Options:<ul><li>Don't change</li><li>1 space</li><li>No space</li>                           | `dropdown` | Don't change  |
