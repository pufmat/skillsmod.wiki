By default, there are following reward types:
* [Attribute](Attribute-Reward)
* [Command](Command-Reward)
* [Scoreboard](Scoreboard-Reward)

If you have an idea for a new reward type, you can suggest it. Reward types can also be added using an API.

## JSON Structure

### Root object:

|Property|Description|
|-|-|
|`required`|A boolean. Defaults to true. If set to false, warning is generated instead of an error when reward fails to load.|
|`type`|A string. Defines the type of the reward.|
|`data`|An `reward_data` element.|