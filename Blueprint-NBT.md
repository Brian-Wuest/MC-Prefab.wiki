Certain items require NBT data if they are provided via quest reward or random reward mods. This page includes the items which require this data as well as what the data looks like.

The reason that this is needed is because they are all the same item. The only difference between one blueprint and another is the NBT data which identifies what type of blueprint it is. Without this data it will by default show as an Advanced Chicken Coop. This is because it was the first one of these "basic" blueprints.

1.  [[Advanced Chicken Coop]]
    1. Enum Name: **AdvancedCoop**
1.  [[Advanced Horse Stable]]
    1. Enum Name: **AdvancedHorseStable**
1.  [[Barn]]
    1. Enum Name: **Barn**
1.  [[Machinery Tower]]
    1. Enum Name: **MachineryTower**
1.  [[Defense Bunker]]
    1. Enum Name: **DefenseBunker**
1.  [[Mineshaft Entrance]]
    1. Enum Name: **MineshaftEntrance**
1.  [[Ender Gateway]]
    1. Enum Name: **EnderGateway**
1.  [[Aqua Base]]
    1. Enum Name: **AquaBase**
1.  [[Grassy Plain]]
    1. Enum Name: **GrassyPlain**
1.  [[Magic Temple]]
    1. Enum Name: **MagicTemple**
1.  [[Greenhouse]]
    1. Enum Name: **GreenHouse**
1.  [[Watch Tower]]
    1. Enum Name: **WatchTower**
1.  [[Welcome Center]] - Not complete yet but will be!
    1. Enum Name: **WelcomeCenter**

Here is an example of what the recipe json looks like for the advanced chicken coop. The important part is the "structureEnumName" value as that will determine which texture to show to the user and which building to create and show in the GUI.

```javascript
{
    "conditions": [
        {
            "type": "prefab:config_recipe",
            "recipeKey": "Advanced Chicken Coop"
        }
    ],
    "type": "minecraft:crafting_shapeless",
    "group": "Advanced Chicken Coop",
    "ingredients": [
        {
            "item": "prefab:item_chicken_coop"
        },
        {
            "item": "prefab:item_pallet_of_bricks"
        }
    ],
    "result": {
        "item": "prefab:item_basic_structure",
        "data": 0,
        "nbt": {
            "ForgeCaps": {
                "prefab:structuresconfiguration": {
                    "configuration": {
                        "structureEnumName": "AdvancedCoop",
                        "structureDisplayName": "Advanced Chicken Coop"
                    }
                }
            }
        },
        "count": 1
    }
}
```