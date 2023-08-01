This config is used to define experience behavior such as how much experience is required to level up or how experience can be gained. 

This is probably the most complex part of configuration.


## Example

```json
{
	"enabled": true,
	"experience_per_level": {
		"type": "expression",
		"data": {
			"expression": "min(level ^ 1.432 + 10, 200)"
		}
	},
	"sources": [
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
	]
}
```

## JSON structure

### Root object

|Property|Description|
|-|-|
|`enabled`|A boolean. Defines if experience is enabled.|
|`experience_per_level`|An 'experience_per_level' object. Defines how much experience is needed to level up and gain point.|
|`sources`|An array of `source` objects.|

### `experience_per_level` object

|Property|Description|
|-|-|
|`type`|A string. Defines the type of the experience per level. Allowed values are `values`, `expression`|
|`data`|An `experience_per_level_data` element.|

### then `experience_per_level_data` object when `type` is `values`

|Property|Description|
|-|-|
|`values`|An array of integers. Each value defines experience needed for each level.|

### then `experience_per_level_data` object when `type` is `expression`

|Property|Description|
|-|-|
|`expression`|An `expression` string that contains arithmetic expression. Variable `level` can be used in the expression.|

### `source` object

|Property|Description|
|-|-|
|`type`|A string. Defines the type of the source.|
|`data`|An `source_data` element.|

## Experience sources

Experience sources can be added by addons.

Builtin experience sources:
- [`kill_entity`](https://github.com/pufmat/skillsmod/wiki/Kill-Entity-Configuration)
- [`mine_block`](https://github.com/pufmat/skillsmod/wiki/Mine-Block-Configuration)
- [`eat_food`](https://github.com/pufmat/skillsmod/wiki/Eat-Food-Configuration)
- [`craft_item`](https://github.com/pufmat/skillsmod/wiki/Mine-Block-Configuration)
