This config is used to define connections between skills.

It is recommended not to edit this file by hand. Use [editor](https://github.com/pufmat/skillsmod/wiki/Editor) instead.

## JSON structure

### Root array

An array of `pair` elements.

### `pair` array

An array of 2 strings. Each string is a skill id from `skills.json`.

## Example

```json
[
	["skill_1", "skill_2"],
	["skill_3", "skill_1"]
]
```