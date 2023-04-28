This config is used to define general properties for category.

## Example

```json
{
	"unlocked_by_default": true,
	"exclusive_root": true,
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

## JSON structure

### Root object

|Property|Description|
|-|-|
|`unlocked_by_default`|A boolean. Defines if category should be unlocked be default.|
|`exclusive_root`|A boolean. Defines if other root skills should lock after unlocking one root skill.|
|`title`|A `text` object.|
|`icon`|An `icon` object.|
|`background`|A string. A texture id.|