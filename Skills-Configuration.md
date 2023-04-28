This config is used to define skills and their positions.

It is recommended not to edit this file by hand. Use [editor](https://github.com/pufmat/skillsmod/wiki/Editor) instead.

## JSON structure

### Root object

An object of `skill` objects, where each key is a skill id.

### `skill` object

|Property|Description|
|-|-|
|`x`|An integer. Defines the X coordinate of the skill.|
|`y`|An integer. Defines the Y coordinate of the skill.|
|`definition`|An string. A definition id from `definitions.json`.|
|`root`|A optional boolean. Defines if skill is root, which means it is unlocked at the beginning.|

## Example

```json
{
	"skill_1": {
		"x": 0,
		"y": 32,
		"definition": "definition_1",
		"root": true
	},
	"skill_2": {
		"x": 64,
		"y": 16,
		"definition": "definition_2",
		"root": true
	},
	"skill_3": {
		"x": -16,
		"y": 0,
		"definition": "definition_2"
	}
}
```