## JSON Structure

### Root object:

|Property|Description|
|-|-|
|`required`|A boolean. Defaults to true. If set to false, warning is generated instead of an error when reward fails to load.|
|`type`|A string. Defines the type of the reward. By default, there is only one type `puffish_skills:attribute`, but more can be added using the API.|
|`data`|An `reward_data` element.|