* [Master Aircraft Data](../blob/master/src/data/aircraft-data.json)

---

## Custom aircraft data .json file

A custom aircraft data .json file overwrites any existing data for each type, or adds it to an existing dataset. It needs to be referenced in the `fs-ai-tools.aircraftDataFilePath` setting. See the Master Aircraft Data file for data layout reference.

### Example
```json
{
	"types": {
		"Airbus": {
			"types": {
				"A332": { "wingspan": 197.83 }
			}
		},
		"Boeing": {
			"types": {
				"B74S": {
					"name": "747SP",
					"search": ["747SP"],
					"series": "747",
					"wingspan": 195.67
				}
			}
		}
	}
}
```

The above example changes the A332's wingspan, and adds a completely new aircraft type (B74S) to the data.