This config is used to define experience behavior. 

This is probably the most complex part of configuration.

## JSON structure

### Root object

|Property|Description|
|-|-|
|`enabled`|A boolean. Defines if experience is enabled.|
|`experience_per_level`|An array of integers. Defines how much experience is needed to level up and gain point.|
|`sources`|An array of `source` objects.|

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

## Example

```json
{
	"enabled": true,
	"experience_per_level": [
		10,
		20,
		30,
		40,
		50
	],
	"sources": [
		{
			"type": "puffish_skills:kill_entity",
			"data": {
				"modifiers": [
					{
						"conditions": [
							{
								"type": "entity",
								"data": {
									"entity": "pig"
								}
							}
						],
						"type": "multiply",
						"data": {
							"value": 2.5
						}
					}
				],
				"anti_farming": {
					"enabled": true,
					"limit_per_chunk": 15,
					"reset_after_seconds": 300
				}
			}
		},
		{
			"type": "puffish_skills:mine_block",
			"data": {
				"modifiers": [
					{
						"conditions": [],
						"type": "fixed",
						"data": {
							"value": 1
						}
					},
					{
						"conditions": [
							{
								"type": "block",
								"data": {
									"block": "stone"
								}
							}
						],
						"type": "addition",
						"data": {
							"value": 3
						}
					},
				]
			}
		}
	]
}
```