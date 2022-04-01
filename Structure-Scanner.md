Structure Scanners scan a large area around the player to find resource nodes with `/resourcespawner scan`<br>
All scanners are run in the order they are defined in the config.

## Settings common to all scanners

String **`type` (Required)**<br>
Which scanner this is; should be a [namespaced ID](https://minecraft.fandom.com/wiki/Resource_location)<br>
If no namespace is provided, a default of `resourcespawner` will be assumed

int **`min_range`** (Default 0)<br>
The minimum range at which this will detect resources

int **`max_range`** (Default 2147483647)<br>
The maximum range at which this will detect resources

int **`max_results`** (Default 64)<br>
The maximum number of scan results that will be listed.

Object **`display_names`**<br>
A map of display names to show. values must be Strings

## Coordinate Scanner
`resourcespawner:coordinate`

Lists the exact coordinates of spawned structures in range.<br>
Example message format: `Display Name (298,63,45)`

## Direction Scanner
`resourcespawner:direction`

Lists the direction and/or distance to each spawned structure in range.<br>
Example message format: `Display Name (24km NW)`

boolean `show_distance` (Default false)<br>
If true, this will show the distance to the resource node.

boolean `use_distance_prefixes` (Default true)<br>
If true, large distances such as 10000m will be shortened to 10km

boolean `show_direction` (Default false)<br>
If true, this will show which direction the structure is in (N/E/S/W/UP/DOWN)

boolean `use_intercardinals` (Default true)<br>
If true, `show_direction` will also use intercardinals (NW/NE/SE/SW)

boolean `use_secondary_intercardinals` (Default false)<br>
If true, show_direction will also use secondary intercardinals (NNW/NNE/ENE/ESE/SSE/SSW/WSW/WNW)

***
##### Configuration
*Structure scanners are not required*
Shown below is an example of each structure scanner
```js
{
    structure_scanners: [
        {
            //namespace not required for built-in stuff
            type: coordinate
            //list all structures within 1km
            min_range: 0
            max_range: 1000
            //only list 10 structures to avoid spamming the chat
            max_results: 10
            //set user friendly display names
            display_names: {
                iron_rock: Iron Ore Rock
            }
        }
        {
            //namespace not required for built-in stuff
            type: direction
            //list all structures within 1km-5km
            min_range: 1000
            max_range: 5000
            //list 10 structures to avoid spamming the chat
            max_results: 10
            //set friendly display names
            display_names: {
                iron_rock: Iron Ore Rock
                oak: Oak Tree
            }
            //show the distance to the structures
            show_distance: true
            use_distance_prefixes: true
            //show the direction without secondary intercardinals
            show_direction: true
            use_intercardinals: true
            use_secondary_intercardinals: false
        }
    ]
}
```