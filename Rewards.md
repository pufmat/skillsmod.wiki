By default, there are following reward types:
* [Attribute](Attribute-Reward)
* [Command](Command-Reward)
* [Scoreboard](Scoreboard-Reward)

More reward types can be added using an API.

## JSON Structure

### Root object:

|Property|Description|
|-|-|
|`required`|A boolean. Defaults to true. If set to false, warning is generated instead of an error when reward fails to load.|
|`type`|A string. Defines the type of the reward.|
|`data`|An `reward_data` element.|