By default, there are following parameters:
* [Player Effect](Player-Effect-Experience-Source-Calculation-Parameter)

Keep in mind that parameters are used under different names by various [Experience Sources](Experience-Source). 

## JSON Structure

### Root object

|Property|Description|
|-|-|
|`fallback`|A number. Defines the fallback value. When set, warning is generated instead of an error when the parameter fails to load.|
|`type`|A string. Defines the type of the parameter.|
|`data`|An `parameter_data` element.|