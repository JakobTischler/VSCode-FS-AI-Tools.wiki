Matches all aircraft to aircraft types, then groups them by those aircraft types, optionally sorts by wingspan, and outputs the list which each group separated by a defined number of empty lines.

Additionally, when using this command in a `Flightplans….txt` file, adds aircraft name and livery variation comments before each block. The variations must be either separated by " - " or be in parentheses " (variation name)".

The wingspan is defined in the base aircraft data and can be adjusted or appended in the custom aircraft data .json file, as defined in `fs-ai-tools.aircraftDataFilePath`.

![group-by-aircraft-type](https://user-images.githubusercontent.com/748857/213260692-eddf3c9c-2b0c-4074-b28c-701db088af28.png)

---

## Settings

| Config option                                    | Description                                                                                        | Type   | Default |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------- | ------ | ------- |
| `fs-ai-tools.groupByAircraftType._ShowInContextMenu` | Adds the \"Group by Aircraft Type\" command to the context menu when a `Aircraft….txt` or `Flightplan….txt` file is open. | `bool` | `false` |
| `fs-ai-tools.groupByAircraftType.emptyLinesBetweenGroupsAircraftTxt` | Number of empty lines to create between aircraft type groups in the `Aircraft….txt` file. Must be larger than 0. | `integer` | 1 |
| `fs-ai-tools.groupByAircraftType.emptyLinesBetweenGroupsFlightplansTxt` | Number of empty lines to create between aircraft type groups in the `Flightplans….txt` file. Must be larger than 0. | `integer` | 2 |
| `fs-ai-tools.groupByAircraftType.sortByWingspan` | If active, the aircraft groups are sorted by their respective wingspans in descending order. The wingspan values can be defined in the custom aircraft data JSON file (*`fs-ai-tools.aircraftDataFilePath`*). | `bool` | `true` |
| `fs-ai-tools.groupByAircraftType.addWingspanToGroupHeadline` | Defines if the wingspan is to be appended to the aircraft type name, and if so which unit it should use.<br /><br />Options:<ul><li>Off *(Doesn't append the wingspan)*</li><li>Imperial *(Appends the wingspan, converted to feet)*</li><li>Metric *(Appends the wingspan, converted to meters)*</li></ul> | `dropdown` | `Off` |
| `fs-ai-tools.groupByAircraftType.addCountToGroupHeadline` | Appends the number of aircraft that each aircraft type has to the type headline (e.g. \"… [13]\"). | `bool` | `true` |