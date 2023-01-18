Renames the flightplan files ("Aircraft…", "Airports…", "Flightplans…") in the current file's folder to a pre-defined pattern. The pattern can hold different placeholders (`{name}`, `{icao}` etc.), which will then be replaced with user-input data. As in `Create Aircraft` templates, placeholders can have optional suffixes (defined as anything after the `?`) that will be used if the placeholder is actually used, and otherwise omitted. If a placeholder receives an empty value, it will be removed from the filename.

The function is also available in VS Code's file explorer pane's file context menu (on either `Aircraft….txt`, `Airports….txt` and `Flightplans….txt` file).

---

## Example
`{Base}_{season?_}{icao?_}{name}` will become `Flightplans_Wi2021_AAL_American Airlines.txt`, and respectively `Aircraft…` and `Airports…`.

**Available placeholders**
* `Base` → "Aircraft", "Airports", "Flightplans"
* `base` → "aircraft", "airports", "flightplans"
* `name` → Airline name
* `icao` → ICAO
* `callsign` → Callsign
* `author` → Author name
* `season` → Can be either full season or shortened, will be shortened either way
  * "Summer 2021" → "Su21"
  * "Winter 2020-2021" → "Wi2021"
  * "Winter 2020/2021" → "Wi2021"
  * "Su21" → "Su21"
  * "Wi2021" → "Wi2021"

---

## Settings

| Config option                                    | Description                                                                                        | Type   | Default |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------- | ------ | ------- |
| `fs-ai-tools.renameFiles._ShowInContextMenu` | Adds the \"Rename Files\" command to the context menu when an `Aircraft….txt`, `Airports….txt` or `Flightplan….txt` file is open. | `bool` | `true` |
| `fs-ai-tools.renameFiles.filenameTemplate` | The format with which the files will be renamed. Available placeholders: `{Base}`, `{base}`, `{name}`, `{icao}`, `{callsign}`, `{author}`, `{season}` | `string` | `{Base}_{icao?_}{name}` |
| `fs-ai-tools.renameFiles.replaceSpacesWithUnderscores` | If activated, the spaces **within** a placeholder will be replaced with underscores (\"_\"). Spaces defined in the template itself will remain. | `bool` | `false` |