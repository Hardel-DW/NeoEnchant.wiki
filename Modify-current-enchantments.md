# Modify current enchantments.
If you're here, is it because you want to modify an enchantment so that it's max level, or is it effects ?

## Introduction
It's easy, 
1. Open the datapack in the editor of your choice, I recommend Visual Studio Code. 
2. Go to in folder named `data`, then open `enchantplus` and finally open the folder named `enchantment`. 
3. Once you're in the `enchantments` folder, open the enchantments of your choice, which are .json files.

## Structure
Don't worry, I'll explain everything.

```json
{
    "description": {
        "translate": "enchantment.enchantplus.life_steal",
        "fallback": "Life Steal"
    },
    "supported_items": "#minecraft:enchantable/weapon",
    "primary_items": "#minecraft:enchantable/sword",
    "weight": 4,
    "max_level": 3,
    "min_cost": {
        "base": 5,
        "per_level_above_first": 15
    },
    "max_cost": {
        "base": 35,
        "per_level_above_first": 12
    },
    "anvil_cost": 2,
    "slots": [
        "mainhand"
    ]
}
```

## Increase or decrease the maxiumum level of an enchantment
To raise or lower the level, simply change the `max_level` value to the value of your choice, save and reload your world.

## Increase melting cost on anvil
Modifies the value in `anvil_cost`

## Make the enchantment appear more often in the table?
Modifies the value in `weight` for a very frequent occurrence use 10 and 1 being the rarest like Silk Touch.

## Modify the minimum enchantment level in the table 
Modifies the value of `min_cost`, base corresponds to the minimum level.
per_level_above_first, defines the difficulty of obtaining level 2 then level 3...

## Items Supported
Now you want the enchantment to work on more items?
It's a little more complicated, but very easy, `supported_items` defines the list of items that are supported. You can use one of the tags already present.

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
| #minecraft:enchantable/bow | Bow, Crossbow |
| #minecraft:enchantable/trident | Trident |
| minecraft:mace           | Mace |

The second possibility is simply a list of items, modify supported_items like that, for each new items, add quotation marks and item identifier with a comma at the end, except for the last one.
```json
  "supported_items": [
    "minecraft:diamond_sword",
    "minecraft:iron_sword"
  ]
```

Last thing if the enchantment was intended for the legs, and you want to add the helmet as well.
You'll need to modify the "slots" property.
You can use :
- mainhand
- offhand
- head
- chest
- legs
- feet

## Modify even more easily with Misode website
[https://misode.github.io/enchantment/](https://misode.github.io/enchantment/)
Simply copy the ".json" code and paste it into the bottom right-hand corner of the site.
Modify the values with the interface, copy the code and replace the datapack code.
![image](https://github.com/Hardel-DW/NeoEnchant/assets/42413417/7f52c57a-08c4-4d17-bfc1-88f03ab86491)
