Reads the data from an `aifp.cfg` file in the same directory (if present), and uses that data to create the header for the current flightplan file. See [Create Flightplan Header](https://github.com/JakobTischler/VSCode-FS-AI-Tools/wiki/Feature:-Create-Flightplan-Header) for example.

---

## Settings

| Config option                                                  | Description                                                                                                            | Type   | Default |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------ | ------- |
| `fs-ai-tools.createFlightplanHeaderFromAifp.showInContextMenu` | Adds the \"Create Flightplan Header from aifp.cfg\" command to the context menu when a `Flightplan….txt` file is open. | `bool` | `true`  |