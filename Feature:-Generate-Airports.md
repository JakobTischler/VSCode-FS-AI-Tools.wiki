Extracts the airports from a `Flightplans.txt` file, and uses an [airports master file](https://github.com/JakobTischler/VSCode-FS-AI-Tools/wiki/Data:-Master-Airports-File) (containing every possible airport entry) to create this flightplan's `Airports.txt` file. The file path to the master file must be provided in the `fs-ai-tools.masterAirportsFilePath` setting.

---

## Settings

| Config option                                    | Description                                                                                        | Type   | Default |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------- | ------ | ------- |
| `fs-ai-tools.generateAirports.showInContextMenu` | Adds the \"Generate Airports\" command to the context menu when a `Flightplans….txt` file is open. | `bool` | `false` |
| `fs-ai-tools.masterAirportsFilePath` | File path of the master airports file | `string` |  |