This is the general config of the mod.

## Example

```json
{
	"version": 1,

	"show_warnings": true

	"categories": [
		"combat",
		"mining"
	]
}
```

## JSON structure

### Root object

|Property|Description|
|-|-|
|`version`|An integer. Defines version of the configuration.|
|`show_warnings`|An boolean. Defines if warning should be shown in the game logs.|
|`categories`|An array of strings. Defines the categories, and their order in GUI.|