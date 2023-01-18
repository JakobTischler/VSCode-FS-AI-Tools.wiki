Uses a series of text input boxes to created a header with flightplan data (name, icao, callsign, author, season and/or FS version). Tries to read the airline name and ICAO code from the filename.

Uses the template defined in  `fs-ai-tools.createFlightplanHeader.template`. The template can use the following placeholders:
* `{airline}`: Airline name
* `{icao}`: ICAO
* `{callsign}`: Callsign (will be transformed to uppercase characters)
* `{author}`
* `{season}`
* `{fsx}`

---

## Notes
* `{fsx}` will be converted to "FSXDAYS=TRUE/FALSE"
* Each placeholder can have an optional suffix text that only gets added if the placeholder is used and has a value. The suffix is anything after a question mark (`?`), e.g. `{icao?, }` means there will be a comma and a space after the ICAO, while `{icao?---}` will have three dashes (`-`) after the ICAO.
* Enter a line break using `[Shift]`+`[Enter]`.

---

## Example
### Template
```
//{fsx}
//{airline? | }{icao? | }"{callsign}"
//{author?, }{season}
```

### Result
```
//FSXDAYS=FALSE
//DC Aviation | DCS | "TWIN STAR"
//Morten Blindheim, Su19
```

---

## Settings

| Config option                                 | Description                                                                                     | Type   | Default |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------ | ------- |
| `fs-ai-tools.createFlightplanHeader.showInContextMenu` | Adds the \"Create Flightplan Header\" command to the context menu when a `Flightplan….txt` file is open. | `bool` | `true`  |
| `fs-ai-tools.createFlightplanHeader.template` | The template for the header text, wherein placeholders will be replaced with data from athe `aifp.cfg` file. Available placeholders: `{airline}`, `{icao}`, `{callsign}`, `{author}`, `{season}`, `{fsx}`.<br /><br /><ul><li>`{fsx}` will be converted to \"FSXDAYS=TRUE/FALSE\"</li><li>To add optional text after a value (will only be added if the value exists), use `{icao?textAfterValue}`.</li><li>Enter a line break using `[Shift]`+`[Enter]`.</li> | `string` | `//{fsx}`<br />`//{airline? \| }{icao? \| }"{callsign}"`<br />`//{author?, }{season}\n\n`  |