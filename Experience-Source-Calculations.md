Experience Source Calculations are used to calculate experience based on various conditions and parameters. This is based on expressions, you can read more about them [here](https://github.com/pufmat/skillsmod/wiki/Expressions).

Experience Source Calculations for example allow creating [Experience Source](Experience-Source) that gives experience when player mines a specific block, or calculate experience based on the health of the killed monster.

There are a few built-in conditions and parameters that are reused across various [Experience Source](Experience-Source) that use Experience Source Calculations.

## Json Structure

### `calculations` object

|Property|Description|
|-|-|
|`conditions`|An `conditions` object. Defines calculation conditions.|
|`parameters`|An `parameters` object. Defines calculation parameters.|
|`experience`|An array of `calculation` object. Defines calculation that are executed in order.|

### `conditions` object

An object of `condition` objects, where each key is a condition id.

### `parameters` object

An object of `parameter` objects, where each key is a parameter id.

### `condition` object

|Property|Description|
|-|-|
|`type`|A string. Defines the type of the condition.|
|`data`|An `condition_data` element.|

### `parameter` object

|Property|Description|
|-|-|
|`type`|A string. Defines the type of the parameter.|
|`data`|An `parameter_data` element.|