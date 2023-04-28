This config is used to create skill definitions to use them as templates in skills config.

## JSON structure:

### Root object:

An object of `definition` objects, where each key is a definition id.

### `definition` object:

|Property|Description|
|-|-|
|`title`|A `text` object.|
|`description`|An `text` object. This property is optional.|
|`frame`|A string. Defines the type of skill frame. Is the same as advancement frame.|
|`icon`|An `icon` object. Defines the icon.|
|`rewards`|An array of `reward`. Defines rewards applied after the skill in unlocked.|
|`cost`|An integer. Describes how many points are required to unlock this skill. This property is optional, default value is `1`.|

### `reward` object:

|Property|Description|
|-|-|
|`type`|A string. Defines the type of the reward. By default, there is only one type `puffish_skills:attribute`, but more can be added using the API.|
|`data`|An `reward_data` element.|

### `reward_data` object when `type` is `puffish_skills:attribute`:

|Property|Description|
|-|-|
|`attribute`|A string. An attribute id.`|
|`value`|An integer. Defines attribute modifier value.`|
|`operation`|An integer. Defines attribute modifier operation.`|