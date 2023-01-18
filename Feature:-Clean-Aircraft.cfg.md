*All changes are configurable.*

* Renumber `fltsim.x` entries
* Convert `atc_airline` callsigns to uppercase
* Remove unnecessary lines (configurable), e.g.:
  * `atc_flight_number=…`
  * `atc_heavy=0` (only `0`, not `1`)
  * `atc_id=` (if no reg is set)
  * `atc_id_color=…`
  * `visual_damage=…`
* Sort entry property lines (configurable)

---

## Settings

| Config option                                         | Description                                                                                                                                                                             | Type           | Default                                                                             |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ----------------------------------------------------------------------------------- |
| `fs-ai-tools.cleanAircraftCfg._ShowInContextMenu`     | Adds the \"Clean Aircraft.cfg\" command to the context menu when an `aircraft.cfg` file is open.                                                                                        | `bool`         | `true`                                                                              |
| `fs-ai-tools.cleanAircraftCfg.callsignsUppercase`     | Converts all `atc_airline=…` callsigns to uppercase.                                                                                                                                    | `bool`         | `true`                                                                              |
| `fs-ai-tools.cleanAircraftCfg.removeUnusedLines`      | Removes the lines defined in *`#fs-ai-tools.cleanAircraftCfg.removeUnusedLinesItems#`* from the fltsim entries.                                                                         | `bool`         | `true`                                                                              |
| `fs-ai-tools.cleanAircraftCfg.removeUnusedLinesItems` | List of `fltsim` entry lines to be removed.<br/>* `key=value` for distinct values<br/>* `key=*` for any non-empty value<br/>* `key=_` for only empty values<br/>* `key` for all values. | `string array` | `["atc_id=_", "atc_id_color", "atc_flight_number", "atc_heavy=0", "visual_damage"]` |