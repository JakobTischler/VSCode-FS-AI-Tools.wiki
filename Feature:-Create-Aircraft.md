From a list of registrations, use a fltsim entry template file to create entries in the `aircraft.cfg` for each registration. Operator name, ICAO, callsign and author can be supplied (via text input boxes). Also optionally creates folders for those aircraft, and optionally copies texture.cfg to them.
* List of registrations can be the following (`> ... <` indicate the selection start and end):
  * One block selection of all (1 reg per line, where each item is 7 characters or less)
    ```
    >N12345
     F-ABCD
     ZS-ABC<
	```
  * Multi selection with each reg selected separatedly (where each item is 7 characters or less)
    ```
    >N12345<
    >F-ABCD<
    >ZS-ABC<
	```
  * List of flightplans (selection has to start at "AC#") (reg will be picked out), This is only valid in flightplans.txt files, not in aircraft.txt files.
    ```log
    >AC#1,N12345,1%,5WEEKS,IFR,0/18:59,@0/20:02 ...
     AC#2,F-ABCD,1%,5WEEKS,IFR,0/18:59,@0/20:02 ...
     AC#3,ZS-ABC,1%,5WEEKS,IFR,0/18:59,@0/20:02 ... <
	```
* The template file can have four placeholder types. The placeholders will be replaced with the registrations/user data input.
  * Registration: `{reg}`
  * Operator/Airline: `{operator}`
  * ICAO: `{icao}`
  * Callsign: `{callsign}`
  * Author: `{author}`
* Each input data point is optional. If not supplied, it will be removed from the created entry.
* Each placeholder can have an optional separator that only gets used if the placeholder is used. The separator is anything after a question mark (?), e.g. `{reg? }` means there will be one space after the registration, while `{icao?---}` will have three dashes (-) after the ICAO.
* The new fltsim.X number will be based on the last existing entry number in the `aircraft.cfg` file.
* The template file has to be in the aircraft folder, on the same hierarchical level as the `aircraft.cfg` file.
* Template file paths must be added to the "FS AI Tools → Create Aircraft → Templates" setting (`fs-ai-tools.createAircraft.templates`).
  * *If adding them in the JSON settings file, please note that backslashes have to be escaped.*
* The corresponding texture folder creation has three settings:
  * Create folders → Folders will always be created
  * Don't create folders → Folders will never be created
  * Ask everytime → You will be asked everytime you run the "Create Aircraft" function
* If there is a `texture.cfg` file on the same hierarchical level as the `aircraft.cfg`/template file, it can optionally be copied to the newly created folders. This can be toggled in the settings.

---

## Template file example "fltsim-template.cfg"
```cfg
[fltsim.0]
title=HTAI Cessna 172 Skyhawk {reg? }{icao?-}{operator}
sim=HTAI Cessna 172 Skyhawk
model=
texture={reg? }{icao?-}{operator}
atc_airline={callsign}
ui_manufacturer=Henry Tomkiewicz
ui_type=Cessna 172 Skyhawk
ui_variation={reg? }{operator}
atc_parking_codes={icao?,}GA2J,C172
atc_parking_types=RAMP
ui_createdby={author}
```

---

## Settings

| Config option                                 | Description                                                                                     | Type   | Default |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------ | ------- |
| `fs-ai-tools.createAircraft._ShowInContextMenu` | Adds the \"Create aircraft\" command to the context menu when text is selected. | `bool` | `true`  |
| `fs-ai-tools.createAircraft.copyTextureCfgToTextureFolder` | If a `texture.cfg` file exists in the aircraft folder, copy it to the newly created texture folders. | `bool` | `true`  |
| `fs-ai-tools.createAircraft.copyTitlesToClipboard` | Copy the titles of the created fltsim entries to the clipboard. | `bool` | `true`  |
| `fs-ai-tools.createAircraft.createFolders` | Defines if a how the texture folders will be created.<br /><br />Options:<br /><ul><li>Create *(Always creates the texture folders in the template's directory)*<li></li>Don't create *(Never creates the texture folders in the template's directory)*<li>Ask everytime *(You will be asked during the data input process if the texture folders should be created)*</li></ul> | `dropdown` | `Create`  |
| `fs-ai-tools.createAircraft.templates` | List of templates (file paths) | `string array` | `["K:\\Prepar3D\\_AI Aircraft\\HTAI\\HTAI Cessna 172 Skyhawk\\fltsim-template.cfg"]`  |
