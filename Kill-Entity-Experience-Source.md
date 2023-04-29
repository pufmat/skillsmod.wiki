## JSON Structure:

### `source_data` object when `type` is `kill_entity`:

|Property|Description|
|-|-|
|`modifiers`|An array of `modifier` object.|
|`anti_farming`|An `anti_farming` object.|

### `modifier` object:

|Property|Description|
|-|-|
|`conditions`|An optional array of `condition` objects.|
|`type`|A string. Defines the type of the modifier.|
|`data`|An `modifier_data` element.|

### `modifier_data` object when `type` is `multiply`:

|Property|Description|
|-|-|
|`value`|A float.|

### `modifier_data` object when `type` is `addition`:

|Property|Description|
|-|-|
|`value`|A float.|

### `modifier_data` object when `type` is `fixed`:

|Property|Description|
|-|-|
|`value`|A float.|

### `condition` object:

|Property|Description|
|-|-|
|`type`|A string. Defines the type of the condition. |
|`data`|An `condition_data` element.|

### `condition_data` object when `type` is `entity`:

|Property|Description|
|-|-|
|`entity`|A string. Defines the entity type.|

### `condition_data` object when `type` is `tag`:

|Property|Description|
|-|-|
|`tag`|A string. Defines the entity type tag.|

### `anti_farming` object:

|Property|Description|
|-|-|
|`enabled`|A boolean. Defines if anti farming is enabled.|
|`limit_per_chunk`|An integer. Defines how many mobs can be killed per chunk. When the limit is hit player gain no experience in that chunk.|
|`reset_after_seconds`|An integer. Defines the time after which limit should be reset.|

## Example

```json
{
	"type": "puffish_skills:kill_entity",
	"data": {
		"modifiers": [
			{
				"type": "multiply",
				"data": {
					"value": 2.5
				},
				"conditions": [
					{
						"type": "entity",
						"data": {
							"entity": "pig"
						}
					}
				]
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