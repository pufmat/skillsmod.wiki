# Category Configuration

This config is used to define general properties for category.

## JSON structure

### Root object

|Property|Description|
|-|-|
|`unlocked_by_default`|A boolean. Defines if category should be unlocked be default.|
|`title`|A `text` object.|
|`icon`|An `icon` object.|
|`background`|A string. A texture id.|

## Example

```json
{
	"unlocked_by_default": true,
	"title": "Title_1",
	"icon": {
		"type": "item",
		"data": {
			"item": "dirt"
		}
	},
	"background": "textures/gui/advancements/backgrounds/stone.png"
}
```