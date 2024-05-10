# Modify current enchantments.
If you're here, is it because you want to modify an enchantment so that it's max level, or is it effects ?

## Introduction
It's easy, 
1. Open the datapack in the editor of your choice, I recommend Visual Studio Code. 
2. Go to in folder named `data`, then open `enchantplus` or `minecraft`.
3. To add or remove enchantments from the table, modify the following files: `data > minecraft > tags > enchantment > non_treasure.json`
4. Update the list.

## Add entry :
Copy this code and paste them, You can found the id with the command /enchant, Check the commas, only the last element should not have any.
```json
    {
      "id": "Here put the id of enchantments",
      "required": false
    }
```

## Remove entry :
Delete only 4 line, Check the commas, only the last element should not have any.


## Trading ?
You can modify other "tag" files, like "tradeable.json" it correspond to villager.