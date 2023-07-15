This mod adds new attributes to allow more configuration options.

Some attributes work differently, instead of providing a value they modify dynamic values (for example damage dealt by attacking) using addition or multiplication. They work like normal attributes, but their base value is internally incremented by the dynamic value. Base value of these attributes is set to 0 by default and should not be changed. Setting it to a value other than 0 would work as addition to dynamic value. These attributes are marked as dynamic in the list below.

List of built-in attributes:
* `puffish_skills:player.stamina` - Allows to change hard coded stamina value (default is 4). Stamina determines how much exhaustion player must collect to decrease food/saturation points.

* `puffish_skills:player.melee_damage` - (dynamic) Modifies damage dealt using melee weapons.
* `puffish_skills:player.ranged_damage` - (dynamic) Modifies damage dealt using ranged weapons.
* `puffish_skills:player.fortune` - (dynamic) Modifies fortune enchant when mining a block, also applies without using fortune enchant.
* `puffish_skills:player.healing` - (dynamic) Modifies how much health is restored by natural regeneration.
* `puffish_skills:player.jump` - (dynamic) Modifies how high player can jump.
* `puffish_skills:player.resistance` - (dynamic) Modifies resistance of a player.
* `puffish_skills:player.mining_speed` - (dynamic) Modifies mining speed of a player.