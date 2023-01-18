* Displays a custom view that shows airline data such as the logo, ICAO code, callsign, author, season, visited airports as well as used aircraft types.
* Requires an `aifp.cfg` file in the flightplan directory, containing the airline metadata.
* Logo will be searched in flightplan directory ("logo.png/jpg" or "[callsign].png/jpg") or a custom logo directory ("directory/[callsign].png/jpg")
* Custom logo directory path can be set with the `fs-ai-tools.airlineView.logoDirectoryPath` setting.
* Can use [master airports file](https://github.com/JakobTischler/VSCode-FS-AI-Tools/wiki/Data:-Master-Airports-File) (`fs-ai-tools.masterAirportsFilePath`) if an airport is not found in flightplan's Airports.txt file.
* Routemap view, using [Great Circle Mapper](http://www.gcmap.com/). Each aircraft type can be toggled.

---

## Preview

![airline-view](https://user-images.githubusercontent.com/748857/213243120-7bfc5a7d-f441-4420-bdf6-7fe2522beaf6.png)

---

## Settings

| Config option                        | Description                                                                                                                                                                                                      | Type     | Default |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------- |
| `fs-ai-tools.airlineView._ShowInContextMenu`   | Adds the \"Airline View\" command to the context menu when an `Aircraft.txt` or `Flightplans.txt` file is open. | `bool` |        `false` |
| `fs-ai-tools.airlineView.distanceUnit`   | Defines the unit used to display the segment distances.<br /><br />Options:<ul><li>km *(kilometers)*</li><li>mi *(miles)*</li><li>nm *(nautical miles)*</li></ul> | `dropdown` |        `nm` |
| `fs-ai-tools.airlineView.logoDirectoryPath`   | Absolute path to a directory containing airline logo files. | `string` |     |