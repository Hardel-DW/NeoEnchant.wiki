# Custom Enchantments :
Here, you will find all the custom enchantments that are available in the mod/datapack. 
Note for Fire Aspect, he is incompatible with Poison Aspect.

| Enchantment                | Max Level | Items                                    | Description                                                        | Min Cost Base            | Incompatibilities                          |
|----------------------------|-----------|------------------------------------------|--------------------------------------------------------------------|--------------------------|--------------------------------------------|
| Armored                    | 4         | minecraft:elytra                         | For elytra, reduce the damage taken.                               | End City chests          | None                                       |
| Auto Feed                  | Unique    | #minecraft:enchantable/head_armor        | Automatically feeds you every minute.                              | Trading                  | None                                       |
| Bright Vision              | Unique    | #minecraft:enchantable/head_armor        | Gives night vision to the player.                                  | 12                       | None                                       |
| Voidless                   | Unique    | #minecraft:enchantable/head_armor        | If you fall into the void, you briefly gain a levitation effect.   | Villager Trades          | None                                       |
| Anti Venom                 | Unique    | #minecraft:enchantable/chest_armor       | Provides protection against negative effects.                      | Double trading villager  | None                                       |
| Builder Arm                | 5         | #minecraft:enchantable/chest_armor       | Allows you to place and break blocks from a longer distance.       | Double trading villager  | None                                       |
| Life+                      | 5         | #minecraft:enchantable/chest_armor       | Gives the player extra hearts.                                     | 9                        | None                                       |
| Fast Swim                  | Unique    | #minecraft:enchantable/leg_armor         | Grants the player a dolphin Grace effect.                          | Deep Ocean Monument      | None                                       |
| Fear                       | Unique    | #minecraft:enchantable/leg_armor         | Prevents Creeper and TNT explosions when applied.                  | 15                       | None                                       |
| Leaping                    | 2         | #minecraft:enchantable/leg_armor         | Boosts the player.                                                 | 15                       | None                                       |
| Agility                    | 5         | #minecraft:enchantable/foot_armor        | Increases player speed.                                            | 1                        | None                                       |
| Lava Walker                | 4         | #minecraft:enchantable/foot_armor        | Allows the player to walk on lava.                                 | Nether Chest Loot        | Step Assist, Sky Walk                      |
| Sky Walk                   | Unique    | #minecraft:enchantable/foot_armor        | Allows you to fly if there is a 4 blocks gap below your feet.      | 25                       | Lava Walker, Step Assist                   |
| Step Assist                | 3         | #minecraft:enchantable/foot_armor        | Allows you to walk up blocks more easily.                          | Ancient City Chest       | Lava Walker, Sky Walk                      |
| Accuracy Shot              | Unique    | #enchantplus:enchantable/bows            | Arrows fly straight.                                               | 20                       | None                                       |
| Explosive Arrows           | 3         | #enchantplus:enchantable/bows            | Explodes when the arrow hits a block, and destroys blocks.         | Random Loots, Mobs       | Breezing Arrow                             |
| Breezing Arrow             | 3         | #enchantplus:enchantable/bows            | Create an wind explosive when arrow hit block or entity            | Villager Trades          | Explosive Arrow                            |
| Reach                      | 3         | #minecraft:enchantable/sword             | Increases the range of your attack.                                | Villager Trades          | Attack Speed                               |
| Xp Boost                   | 3         | #minecraft:enchantable/sword             | Gain additional experience from killing mobs.                      | 5                        | None                                       |
| Pull                       | Unique    | #minecraft:enchantable/sword             | Get mob eggs when kill monster with 0.1%                           | Villager Trades          | Vein Miner                                 |
| Attack Speed               | 3         | #minecraft:enchantable/sword             | Increases your attack speed.                                       | 8                        | Reach                                      |
| Life Steal                 | 3         | #minecraft:enchantable/weapon            | Drains health from the target and transfers it to the player.      | 5                        | None                                       |
| Poison Aspect              | 4         | #minecraft:enchantable/weapon            | Poisons the mob upon hitting it.                                   | 15                       | Fire Aspect                                |
| Striker                    | 2         | minecraft:mace                           | Calls thunder on hit if stormy; immune to lightning damage.        | Trial chamber (Hard)     | None                                       |
| Wind Propulsion            | 3         | minecraft:mace                           | Create an wind explosive when hit block                            | Villager Trades          | None                                       |
| Magical Water              | Unique    | #minecraft:enchantable/trident           | Set block to waterlogged with the left click.                      | 15                       | None                                       |
| Auto Smelt                 | Unique    | #minecraft:enchantable/mining_loot       | Automatically smelts items.                                        | 20                       | None                                       |
| Mining+                    | Unique    | #minecraft:enchantable/mining_loot       | Lets you mine a 3x3 area.                                          | Villager Trades          | Vein Miner, Bedrock Breaker, Spawner Touch |
| Vein Miner                 | Unique    | #minecraft:pickaxes                      | Breaks all surrounding minerals of the same type when one is mined.| Villager Trades          | Mining+, Bedrock Breaker, Spawner Touch    |
| Bedrock Break              | Unique    | #minecraft:pickaxes                      | Break bedrock, Consumes 200 durability per block                   | Villager Trades          | Spawner Touch, Vein Miner, Mining+         |
| Spawner Touch              | Unique    | #minecraft:pickaxes                      | Allows your pickaxe to retrieve spawners.                          | Villager Trades          | Bedrock Breaker, Vein Miner, Mining+       |
| Timber                     | Unique    | #minecraft:axes                          | Cut down a tree with one strike.                                   | 15                       | None                                       |
| Scyther                    | 3         | #minecraft:hoes                          | Allows transformation of dirt to farmland over x by z surface.     | 12                       | None                                       |

# Items tags :
The following tags are used to group items for enchanting. The tags are used in the enchantment table to filter the items that can be enchanted with the enchantment. The tags are used in the `items` field of the enchantment json file.

| Tags names               | Items                                                                 |
|--------------------------|-----------------------------------------------------------------------|
| #minecraft:enchantable/head_armor | Every Helmet |
| #minecraft:enchantable/chest_armor | Every Chestplate |
| #minecraft:enchantable/leg_armor | Every Leggings |
| #minecraft:enchantable/foot_armor | Every Netherite Boots |
| #minecraft:pickaxes      | Every Pickaxe |
| #minecraft:hoes          | Every Hoe |
| #minecraft:axes          | Every Axe |
| #minecraft:shovels       | Every Shovel |
| #minecraft:enchantable/sword | Every Sword |
| #minecraft:enchantable/mining_loot | Every Pickaxes, Axe, Shovels and Hoes |
| #minecraft:enchantable/weapon | Every Swords, Axes and Maces |
| minecraft:elytra         | Elytra |
| #enchantplus:enchantable/bows | Bow, Crossbow |
| #minecraft:enchantable/trident | Trident |
| minecraft:mace           | Mace |
