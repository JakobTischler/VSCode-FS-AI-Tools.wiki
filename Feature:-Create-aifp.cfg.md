Uses the flightplans.txt [Flightplan Header](https://github.com/JakobTischler/VSCode-FS-AI-Tools/wiki/Feature:-Create-Flightplan-Header) data and creates an aifp.cfg file with that data. If the file already exists, all content will be overwritten.

The header *has to be* in the format of the template defined in `fs-ai-tools.createFlightplanHeader.template`. See [Create Flightplan Header](https://github.com/JakobTischler/VSCode-FS-AI-Tools/wiki/Feature:-Create-Flightplan-Header) for more information.

---

## Settings

| Config option                                 | Description                                                                                     | Type   | Default |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------ | ------- |
| `fs-ai-tools.createAifpCfg.showInContextMenu` | Adds the \"Create aifp.cfg\" command to the context menu when a `Flightplan….txt` file is open. | `bool` | `true`  |