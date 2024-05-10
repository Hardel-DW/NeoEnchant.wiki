# Modifying the effects of an enchantment
If you're here, is it because you want to modify an enchantment so that it's max level, or is it effects ?
Before continuing the following enchantments do not use the ".json" system, so you need knowledge of commands to modify them.
- Mining+
- VeinMiner
- Timber
- Accuracy Shot
- Anti Venom
- Fear
- AutoSmelt, It's a bit special because it modifies the "Loot Tables" in the minecraft folder.

## How to do ?
It's easy, 
1. Open the datapack in the editor of your choice, I recommend Visual Studio Code. 
2. Go to in folder named `data`, then open `enchantplus` and finally open the folder named `enchantment`. 
3. Once you're in the `enchantments` folder, open the enchantments of your choice, which are .json files.
4. Open the .json file of your choice

## This step requires a little more knowledge.
It's simple, very simple, but requires a minimum of skill.

## You want edit just some value ?
Once the file is open in front of you, you'll find a "text" named effects.
This is where the enchantments are described, and it's all in English, so it's pretty easy to understand.
Modify the numbers of your choice and save, then relaunch your world.

An example, Do you want to modify Reach so that it gives more reach, Let's take a look at the file ?
By simply reading the English words, we suspect that it is "amount" that interests us, it contains `base` and `per_level_above_first`

The base corresponds to the value for the level 1 enchantment, `per_level_above_first` represents an added value with each additional level of the enchantment. For a enchantments level 3 this will give (1 + 0.5 + 0.5) Reach.

```json
{
    "anvil_cost": 4,
    "description": {
        "translate": "enchantment.enchantplus.reach",
        "fallback": "Reach"
    },
    "effects": {
        "minecraft:attributes": [
            {
                "name": "enchantment.reach",
                "attribute": "minecraft:player.entity_interaction_range",
                "amount": {
                    "type": "minecraft:linear",
                    "base": 1,
                    "per_level_above_first": 0.5
                },
                "operation": "add_value",
                "uuid": "7b781824-3876-47fa-befc-00b1510a046f"
            }
        ]
    },
    "max_level": 3,
    "max_cost": {
        "base": 21,
        "per_level_above_first": 9
    },
    "min_cost": {
        "base": 3,
        "per_level_above_first": 9
    },
    "slots": [
        "mainhand"
    ],
    "exclusive_set": "#enchantplus:exclusive_set/sword_melee",
    "supported_items": "#minecraft:enchantable/sword",
    "weight": 2
}
```

## You want huge change ?
I recommend working with the Misode site if you want to make big changes.
[https://misode.github.io/enchantment/](https://misode.github.io/enchantment/)
Simply copy the ".json" code and paste it into the bottom right-hand corner of the site.
Modify the values with the interface, copy the code and replace the datapack code, I don't have any particular advice to let you be guided by the menus.

![image](https://github.com/Hardel-DW/NeoEnchant/assets/42413417/7f52c57a-08c4-4d17-bfc1-88f03ab86491)
