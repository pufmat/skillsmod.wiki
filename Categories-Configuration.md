## Each category has following configuration files

- [`category.json`](https://github.com/pufmat/skillsmod/wiki/Category-Configuration)
- [`definitions.json`](https://github.com/pufmat/skillsmod/wiki/Definitions-Configuration)
- [`skills.json`](https://github.com/pufmat/skillsmod/wiki/Skills-Configuration)
- [`connections.json`](https://github.com/pufmat/skillsmod/wiki/Connections-Configuration)
- [`experience.json`](https://github.com/pufmat/skillsmod/wiki/Experience-Configuration)

## JSON structures

### `text` object

The same as game's text object. https://minecraft.fandom.com/wiki/Raw_JSON_text_format

### `icon` object

|Property|Description|
|-|-|
|`type`|A string. Defines the type of the icon. Allowed values are `item`, `effect`, `texture`|
|`data`|An `icon_data` element.|

### then `icon_data` object when `type` is `item`

|Property|Description|
|-|-|
|`item`|A string. An item id.|
|`nbt`|An object. Defines the nbt of the item.|

### `icon_data` object when `type` is `effect`

|Property|Description|
|-|-|
|`effect`|A string. A status effect id.|

### `icon_data` object when `type` is `texture`

|Property|Description|
|-|-|
|`texture`|A string. A texture id.|

