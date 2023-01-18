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

```
					"fs-ai-tools.cleanAircraftCfg._ShowInContextMenu": {
						"type": "boolean",
						"default": true,
						"title": "Add to Context Menu",
						"markdownDescription": "Adds the \"Clean Aircraft.cfg\" command to the context menu when an `aircraft.cfg` file is open.",
						"scope": "window"
					},
					"fs-ai-tools.cleanAircraftCfg.callsignsUppercase": {
						"type": "boolean",
						"default": true,
						"title": "Convert callsigns to uppercase",
						"markdownDescription": "Converts all `atc_airline=…` callsigns to uppercase.",
						"scope": "window"
					},
					"fs-ai-tools.cleanAircraftCfg.removeUnusedLines": {
						"type": "boolean",
						"default": true,
						"title": "Remove unused lines",
						"markdownDescription": "Removes the lines defined in *`#fs-ai-tools.cleanAircraftCfg.removeUnusedLinesItems#`* from the fltsim entries.",
						"scope": "window"
					},
					"fs-ai-tools.cleanAircraftCfg.removeUnusedLinesItems": {
						"markdownDescription": "List of `fltsim` entry lines to be removed.\n\n* `key=value` for distinct values\n\n* `key=*` for any non-empty value\n\n* `key=_` for only empty values\n\n* `key` for all values.",
						"scope": "window",
						"type": "array",
						"items": {
							"type": "string"
						},
						"default": [
							"atc_id=_",
							"atc_id_color",
							"atc_flight_number",
							"atc_heavy=0",
							"visual_damage"
						]
```
