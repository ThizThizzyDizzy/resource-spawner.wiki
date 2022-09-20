Conditions check the area around a spawn for specific features before allowing it to continue

## Common settings

String **`type` (Required)**<br>
Which condition this is; should be a [namespaced ID](https://minecraft.fandom.com/wiki/Resource_location)<br>
If no namespace is provided, a default of `resourcespawner` will be assumed

## Cube Fill
`resourcespawner:cube_fill`

**WARNING: Using this with a large radius may cause a significant amount of lag from loading and unloading chunks!**

Checks the block types in a cube centered on the spawn location

int **`radius`** (Default 0)<br>
The radius of the cube, not including the center block (radius of 1 means 3x3x3, 2 means 5x5x3, etc.)<br>
If the cube extends below the bottom of the world or past world height, every position outside the world will be skipped

Array **`blocks` (Required)**<br>
A list of blocks to search for<br>
Each entry must be a string, which can match a block name or block tag (ex. #minecraft:fences)

int **`min`**<br>
The minimum number of blocks that must be present. If fewer than this many blocks are found, the condition will fail

int **`max`**<br>
The maximum number of blocks that must be present. If more than this many blocks are found, the condition will fail

double **`min_percent`**<br>
The minimum percentage of blocks that must be present (where 100.0 is 100%) If fewer than this percentage of the total area are the given blocks, the condition will fail

double **`max_percent`**<br>
The maximum percentage of blocks that must be present (where 100.0 is 100%) If more than this percentage of the total area are the given blocks, the condition will fail

boolean **`preload_chunks`** (Default false)<br>
This will load chunks before checking the condition (and unload them afterwards)

## Cube WorldGuard Region
`resourcespawner:cube_wg_region`

(Requires [WorldGuard](https://dev.bukkit.org/projects/worldguard))

Checks for WorldGuard regions in a cube centered on the spawn location (to check just the spawn block, set radius to 0)

int **`radius`** (Default 0)<br>
The radius of the cube, not including the center block (radius of 1 means 3x3x3, 2 means 5x5x3, etc.)<br>
If the cube extends below the bottom of the world or past world height, every position outside the world will be skipped

Array **`regions`**<br>
A list of regions to search for<br>
Each entry must be a string, which matches the region ID (name)

boolean **`invert`** (Default false)<br>
If set to true, this will look for any region *except* those listed in `regions`

## Entity Proximity
`resourcespawner:entity_proximity`

Searches for entities in a spherical radius around the spawn location

int **`radius` (Required)**<br?
The radius of the sphere to check

Array **`entities`**<br>
A list of entity types to search for<br>
Each entry must be a string, matching the id of an entity type

boolean **`invert`** (Default false)<br?
If set to true, this will fail if any the listed entities are found

## Block
`resourcespawner:block`

Searches for a specific block in a specific relative location

int **`x_offset`** (default 0)<br>
The X offset of the block to look for

int **`y_offset`** (default 0)<br>
the Y offset of the block to look for

int **`z_offset`** (default 0)<br>
the Z offset of the block to look for

boolean **`invert`** (default false)<br>
if true, this condition will fail if the block matches any of those listed in `blocks`

Array **`blocks` (Required)**<br>
A list of blocks to search for<br>
Each entry must be a string, which can match a block name or block tag (ex. #minecraft:fences)

## Biome
`resourcespawner:biome`<br>
Checks the biome at the spawn location

boolean **`invert`** (default false)<br>
if true, this condition will fail if the biome matches any of those listed in `biomes`

Array **`biomes` (Required)**<br>
A list of biomes to search for<br>
Each entry must be a string, matching the biome name

## World Time
`resourcespawner:world_time`

Checks that the world time is within a specific range (current day time, not total time)

int **`min`**<br>
The minimum time allowed

int **`max`**<br>
The maximum time allowed

## Moon Phase
`resourcespawner:moon_phase`

Checks that the phase of the moon is within a specific range, where 0 is the full moon

int **`min`**<br>
The minimum phase allowed

int **`max`**<br>
The maximum phase allowed

***
## Configuration
Listed below is an example of each condition.<br>
**All settings outside of the conditions are ommitted, see their respective pages for their formats!**
```js
{
    resource_spawners: [
        {
            spawn_providers: [
                {
                    conditions: [
                        {
                            //namespace not required for built-in stuff
                            type: cube_fill
                            //check all blocks in a 401x401x401 cube
                            radius: 200
                            blocks: [
                                //look for air or cave air
                                air
                                cave_air
                            ]
                            // must have at least 50 air blocks
                            min: 50
                            //must be at least 80% air
                            min_percent: 80
                        }
                        {
                            //namespace not required for built-in stuff
                            type: cube_wg_region
                            //check all blocks in a 401x401x401 cube
                            radius: 200
                            regions: [
                                //a list of region names
                                donotspawnstuffhere
                                spawn
                            ]
                            //don't spawn stuff in the above regions
                            invert: true
                        }
                        {
                            //namespace not required for built-in stuff
                            type: entity_proximity
                            //check for entities in a 200 block radius
                            radius: 200
                            entities: [
                                //only spawn near players and items
                                player
                                item
                            ]
                            //one of these entities must be nearby
                            invert: false
                        }
                        {
                            //namespace not required for built-in stuff
                            type: block
                            //relative position
                            x_offset: 0
                            y_offset: -1
                            z_offset: 0
                            blocks: [
                                //a list of blocks to look for
                                lava
                            ]
                            //must not be lava
                            invert: true
                        }
                        {
                            //namespace not required for built-in stuff
                            type: block
                            biomes: [
                                //a list of biomes to check for
                                plains
                            ]
                            //only spawn in plains
                            invert: false
                        }
                        {
                            //namespace not required for built-in stuff
                            type: world_time
                            //must be after noon
                            min: 6000
                            //must be before midnight
                            max: 18000
                        }
                        {
                            //namespace not required for built-in stuff
                            type: moon_phase
                            //must be at least a waning crescent
                            min: 3
                            //must be no later than a waxing crescent
                            max: 5
                        }
                    ]
                }
            ]
        }
    ]
}