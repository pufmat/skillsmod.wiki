Kill Entity Experience Source gives experience when player kills entity. 

This [Experience Source](Experience-Source) uses [Experience Source Calculations](Experience-Source-Calculations).

## Example

The following experience calculates experience based on both experience dropped by the killed entity, and it's max health. This experience source is also limited to maximum 15 kills during the time of 300 seconds.

```json
{
	"type": "puffish_skills:kill_entity",
	"data": {
		"parameters": {
			"dropped_xp": {
				"type": "entity_dropped_experience"
			},
			"max_health": {
				"type": "entity_max_health"
			}
		},
		"experience": [
			{
				"expression": "dropped_xp + max_health / 20"
			}
		],
		"anti_farming": {
			"enabled": true,
			"limit_per_chunk": 15,
			"reset_after_seconds": 300
		}
	}
}
```

## JSON Structure:

### `source_data` object when `type` is `kill_entity`:

|Property|Description|
|-|-|
|`anti_farming`|An `anti_farming` object.|

This experience source uses calculations. Read more about them [here](Experience-Source-Calculations).

Allowed conditions:
- `entity` as [Entity](Entity-Experience-Source-Calculation-Condition)
- `entity_tag` as [Entity Tag](Entity-Tag-Experience-Source-Calculation-Condition)
- `weapon` as [Item](Item-Experience-Source-Calculation-Condition)
- `weapon_tag` as [Item Tag](Item-Experience-Source-Calculation-Condition)

Allowed parameters:
- `player_effect` as [Player Effect](Player-Effect-Experience-Source-Calculation-Parameter)

### `anti_farming` object:

|Property|Description|
|-|-|
|`enabled`|A boolean. Defines if anti farming is enabled.|
|`limit_per_chunk`|An integer. Defines how many mobs can be killed per chunk. When the limit is hit player gain no experience in that chunk.|
|`reset_after_seconds`|An integer. Defines the time after which limit should be reset.|