Mine Block Experience Source gives experience when player mines a block. 

This [Experience Source](Experience-Source) uses [Experience Source Calculations](Experience-Source-Calculations).

## Example

The following experience source gives a player 1 experience when stone is mined.

```json
{
	"type": "puffish_skills:mine_block",
	"data": {
		"conditions": {
			"stone": {
				"type": "block",
				"data": {
					"block": "stone"
				}
			}
		},
		"experience": [
			{
				"condition": "stone",
				"expression": "1"
			}
		]
	}
}
```

## JSON Structure:

### `source_data` object when `type` is `mine_block`:

This experience source uses calculations. Read more about them [here](Experience-Source-Calculations).

Allowed conditions:
- `block` as [Block](Block-Experience-Source-Calculation-Condition)
- `block_tag` as [Block Tag](Block-Tag-Experience-Source-Calculation-Condition)

Allowed parameters:
- `player_effect` as [Player Effect](Player-Effect-Experience-Source-Calculation-Parameter)