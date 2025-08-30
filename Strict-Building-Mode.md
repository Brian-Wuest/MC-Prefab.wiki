# Strict Building Mode (1.21.1 and later)

This is a configuration option introduced to give Server Administrators more control over how buildings are generated in the world and what blocks are replaced, or in this case what blocks are **NOT** replaced.

This mode is **OFF** by default and the Server Administrator must enable it. Once enabled, all blocks *except* for the following cannot be overwritten by this mod's blueprints: Air, Lava, Water. The previously mentioned blocks would be the Vanilla blocks. If a mod replaces these blocks with their own variants for different dimensions or even for the regular dimensions, then those variants would *not* be allowed to be overwritten unless they are added to the overwritable blocks list.

## Configuration Options

- Enabled: 
    - Determines whether or not Strict Building Mode is enabled.
- Operators Can Bypass Restrictions:
    - Determines if server operators can bypass Strict Building Mode.
- Overwritable Blocks:
    - The list of blocks which can be overwritten during building even when Strict Building Mode is Enabled.
    - **Note**: This list must contain the registered name of the block, not the English display name.
        - Examples: 
            - `minecraft:dirt`
            - `minecraft:stone`
            - `minecraft:oak_fence`
            - `minecraft:glowstone`
            - `minecraft:white_stained_glass`
- Overwritable Tags:
    - The list of block tags which can be overwritten during building even when Strict Building Mode is Enabled.
    - For a full list of Vanilla block tags, please see this page from the Minecraft WIKI: <https://minecraft.fandom.com/wiki/Tag#Blocks>
    - **Note**: This list must contain the registered name of the Tag, this includes the mod name (for Vanilla tags this would be `minecraft`).
        - Examples:
            - `minecraft:mineable/shovel`
            - `minecraft:acacia_logs`
            - `minecraft:all_signs`
            - `minecraft:impermeable`
                - Note: This is the various glass types, don't know why they didn't just name it that 🤷.