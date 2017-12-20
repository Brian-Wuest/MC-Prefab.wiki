Certain items require NBT data if they are provided via quest reward or random reward mods. This page includes the items which require this data as well as what the data looks like.

The reason that this is needed is because they are all the same item. The only difference between one blueprint and another is the NBT data which identifies what type of blueprint it is. Without this data it will by default show as an Advanced Chicken Coop. This is because it was the first one of these "basic" blueprints.

1.  [[Advanced Chicken Coop]]
    2. Enum Name: AdvancedCoop
1.  [[Advanced Horse Stable]]
    2. Enum Name: AdvancedHorseStable
1.  [[Barn]]
    2. Enum Name: Barn
1.  [[Machinery Tower]]
    2. Enum Name: MachineryTower
1.  [[Defense Bunker]]
    2. Enum Name: DefenseBunker
1.  [[Mineshaft Entrance]]
    2. Enum Name: MineshaftEntrance
1.  [[Ender Gateway]]
    2. Enum Name: EnderGateway
1.  [[Aqua Base]]
    2. Enum Name: AquaBase
1.  [[Grassy Plain]]
    2. Enum Name: GrassyPlain
1.  [[Magic Temple]]
    2. Enum Name: MagicTemple
1.  [[Greenhouse]]
    2. Enum Name: GreenHouse
1.  [[Watch Tower]]
    2. Enum Name: WatchTower
1.  [[Welcome Center]] - Not complete yet but will be!
    2. Enum Name: WelcomeCenter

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