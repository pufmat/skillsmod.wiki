By default, there are following conditions:
* [Item](Item-Experience-Source-Calculation-Condition)
* [Item Tag](Item-Tag-Experience-Source-Calculation-Condition)
* [Item NBT](Item-NBT-Experience-Source-Calculation-Condition)
* [Block](Block-Experience-Source-Calculation-Condition)
* [Block Tag](Block-Tag-Experience-Source-Calculation-Condition)
* [Entity Type](Entity-Type-Experience-Source-Calculation-Condition)
* [Entity Type Tag](Entity-Type-Tag-Experience-Source-Calculation-Condition)
* [Damage Type](Damage-Type-Experience-Source-Calculation-Condition)
* [Damage Type Tag](Damage-Type-Tag-Experience-Source-Calculation-Condition)

Keep in mind that conditions are used under different names by various [Experience Sources](Experience-Source). 

## JSON Structure

### Root object

|Property|Description|
|-|-|
|`fallback`|A boolean. Defines the fallback value. When set, warning is generated instead of an error when the conditions fails to load.|
|`type`|A string. Defines the type of the condition.|
|`data`|An `condition_data` element.|