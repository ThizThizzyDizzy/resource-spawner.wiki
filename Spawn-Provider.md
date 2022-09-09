Spawn providers spawn something at the given location, such as a structure or entity

## Common settings

String **`type` (Required)**<br>
Which spawn provider this is; should be a [namespaced ID](https://minecraft.fandom.com/wiki/Resource_location)<br>
If no namespace is provided, a default of `resourcespawner` will be assumed

int **`weight`** (Default 1)<br>
Determines the chance of this location provider being picked. Works like the weights in [Loot Tables](https://minecraft.fandom.com/wiki/Loot_table)

Array **`conditions`** (Optional)<br>
A list of Conditions that must be met for this to spawn. See **Conditions** for more details

## Common settings for structure providers
String **`name` (Required)**<br>
The name of the spawn provider, used for saving/loading and for debugging. Must be unique

String **`build_order`**<br>
The order in which blocks will spawn. should be a namespaced id matching that of a Structure Sorter (see **Structure Sorters**)<br>
If no namespace is provided, a default of `resourcespawner` will be assumed<br>
If no build order is listed, the structure will be built in an undefined order

Array **`replace`**<br>
A list of blocks that can be replaced.<br>
Each entry must be a string, which can match a block name or block tag (ex. #minecraft:fences)

**`rotation`**<br> (Default 0)
This is the Y rotation of the spawned structure; should be an integer multiple of 90 or the string `"random"`

boolean **`preload_chunks`** (Default false)<br>
This will load chunks before spawning a structure (and unload them afterwards)

Object **`decay`**<br>
An object that holds all of the decay settings.

## Decay settings
(This goes in the decay object

String **`decay_order`**<br>
The order in which blocks will decay. should be a namespaced id matching that of a Structure Sorter (see **Structure Sorters**)<br>
If no namespace is provided, a default of `resourcespawner` will be assumed<br>
If no decay order is listed, the structure will decay in an undefined order

int **`delay` (Required)**<br>
The time, in ticks, before this structure will decay

Array **`reset_triggers`**<br>
A list of Triggers that can extend the decay time. see **Triggers** for more details

String **`decay_to`** (Default air)<br>
The block to decay to. (ex. air or water)

## Trigger settings<br>
Each Decay trigger has these common settings

int **`delay` (Required)**<br>
The value to reset the decay timer to. This cannot decrease the time

## WorldEdit Schematic
`resourcespawner:we_schematic`

(Requires [WorldEdit](https://dev.bukkit.org/projects/worldedit))<br>
Provides a structure from a schematic readable by WorldEdit<br>
The structure will always spawn with the center of the structure at the spawn location.

String **`file` (Required)**<br>
The path to the schematic file, from the ResourceSpawner folder (a value of `folder/file.schem` would point to the file `.../plugins/ResourceSpawner/folder/file.schem`)

## Entity
`resourcespawner:entity`

Spawns a single entity of the given type

String **`entity` (Required)**<br>
The entity type to spawn

##### Example

```js
{
    resource_spawners: [
        {
            spawn_providers: [
                {
                    //namespace not required for built-in stuff
                    type: entity
                    weight: 1
                    //spawn a sheep
                    entity: minecraft:sheep
                    conditions: [
                    ]
                }
                {
                    //namespace not required for built-in stuff
                    type: we_schematic
                    name: wow_so_cool
                    weight: 1
                    //schematic file
                    file: some/interesting/subfolder/cool_structure.schem
                    conditions: [
                    ]
                    //build from center, namespace not required for built-in stuff
                    build_order: from_center
                    replace: [
                        //replace only air and cave air
                        air
                        cave_air
                    ]
                    decay: {
                        //decay in random order, namespace not required for built-in stuff
                        decay_order: random
                        //decay after 1 hour (72000 ticks)
                        delay: 72000
                        reset_triggers: [
                            {
                                //specific trigger settings ommitted; see Triggers page

                                //reset to 10 minutes
                                delay: 12000 
                            }
                        ]
                        //leave air behind when decaying
                        decay_to: air
                    }
                }
            ]
        }
    ]
}
```