## Example

The following reward executes a command, in this example it gives a diamond for the player every time a skill is unlocked.

```json
{
	"type": "puffish_skills:command",
	"data": {
		"command": "give @s minecraft:diamond"
	}
}
```

## Json Structure

### `reward_data` object when `type` is `puffish_skills:command`:

|Property|Description|
|-|-|
|`command`|A string. A command to execute when the skill is unlocked.|