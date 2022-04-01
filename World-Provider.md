World providers provide a list of worlds a resource spawner may operate in. (a random world from is chosen for each spawn)

## Common Settings
String **`type` (Required)**<br>
Which world provider this is; should be a [namespaced ID](https://minecraft.fandom.com/wiki/Resource_location)<br>
If no namespace is provided, a default of `resourcespawner` will be assumed

int **`weight`** (Default 1)<br>
Determines the chance of this world provider being picked. Works like the weights in [Loot Tables](https://minecraft.fandom.com/wiki/Loot_table)

## Environment
`resourcespawner:environment`

Provides a random world with a certain [Environment](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/World.Environment.html)<br>
All worlds have an equal chance of being selected; For individual weights, make a World Provider for each one

String **`environment`** (Default normal)<br>
The environment to provide. Accepted values are all environments [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/World.Environment.html), as well as `overworld` for the `normal` environment

## UUID
`resourcespawner:uuid`

Provides a set of worlds by their UUIDs<br>
All worlds have an equal chance of being selected; For individual weights, make a World Provider for each one

Array **`worlds` (Required)**<br>
A list of worlds to provide. Each entry must be a string with the String representation of the world's UUID (with dashes!)

boolean **`blacklist`** (Default false)<br>
If set, this will provide all worlds *except* those provided in `worlds`

## Name
`resourcespawner:name`

Provides a set of worlds by their Names<br>
All worlds have an equal chance of being selected; For individual weights, make a World Provider for each one

Array **`worlds`** (Default normal)<br>
A list of worlds to provide. Each entry must be a string with the world's name (Case sensitive!)

boolean **`blacklist`** (Default false)<br>
If set, this will provide all worlds *except* those provided in `worlds`
***
## Configuration
Listed below is an example of each world provider.
All settings outside of the world providers are ommitted, see their respective pages for their formats!
```js
{
    resource_spawners: [
        {
            world_providers: [
                {
                    //namespace not required for built-in stuff
                    type: environment
                    weight: 1
                    //provide all nether-type worlds
                    environment: nether
                }
                {
                    //namespace not required for built-in stuff
                    type: uuid
                    weight: 1
                    worlds: [
                        //list of world UUIDs
                        6943ac80-a52f-4a42-90ed-c9223bfa75f8
                        01234567-89ab-cdef-0123-456789abcdef
                    ]
                    //provide all worlds except these
                    blacklist: true
                }
                {
                    //namespace not required for built-in stuff
                    type: name
                    weight: 1
                    worlds: [
                        //list of world names
                        some_amazing_world
                        another_less_amazing_world
                    ]
                    //provide only these worlds
                    blacklist: false
                }
            ]
        }
    ]
}
```