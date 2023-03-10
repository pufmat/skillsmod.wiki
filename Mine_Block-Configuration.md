# Mine Block Experience Source
## JSON Structure:

### `source_data` object when `type` is `mine_block`:

|Property|Description|
|-|-|
|`modifiers`|An array of `modifier` object.|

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

### `condition_data` object when `type` is `block`:

|Property|Description|
|-|-|
|`block`|A string. Defines the block type.|

### `condition_data` object when `type` is `tag`:

|Property|Description|
|-|-|
|`tag`|A string. Defines the block type tag.|

## Example

```json
{
	"type": "puffish_skills:mine_block",
	"data": {
		"modifiers": [
			{
				"type": "fixed",
				"data": {
					"value": 1
				}
			},
			{
				"type": "addition",
				"data": {
					"value": 3
				},
				"conditions": [
					{
						"type": "block",
						"data": {
							"block": "stone"
						}
					}
				]
			}
		]
	}
}
```