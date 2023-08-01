Take Damage Experience Source gives experience when player takes damage. 

This [Experience Source](Experience-Source) uses [Experience Source Calculations](Experience-Source-Calculations).

## Example

The following experience source gives a player experience value equal to 25% of damage taken.

```json
{
	"type": "puffish_skills:take_damage",
	"data": {
		"parameters": {
			"damage": {
				"type": "damage",
			}
		},
		"experience": [
			{
				"expression": "damage * 0.25"
			}
		]
	}
}
```

## JSON Structure:

### `source_data` object when `type` is `take_damage`:

This experience source uses calculations. Read more about them [here](Experience-Source-Calculations).

Allowed conditions:
- `damage_type` as [Damage Type](Damage-Type-Experience-Source-Calculation-Condition)
- `attacker` as [Entity Type](Entity-Type-Experience-Source-Calculation-Condition)
- `attacker_tag` as [Entity Type Tag](Entity-Type-Tag-Experience-Source-Calculation-Condition)
- `source` as [Entity Type](Entity-Type-Experience-Source-Calculation-Condition)
- `source_tag` as [Entity Type Tag](Entity-Type-Tag-Experience-Source-Calculation-Condition)

Allowed parameters:
- `damage` as just value
- `player_effect` as [Player Effect](Player-Effect-Experience-Source-Calculation-Parameter)