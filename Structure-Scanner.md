Structure Scanners scan a large area around the player to find resource nodes with `/resourcespawner scan`<br>
All scanners are run in the order they are defined in the config.

## Settings common to all scanners

String **`type` (Required)**

Which scanner this is; should be a [namespaced ID](https://minecraft.fandom.com/wiki/Resource_location)

If no namespace is provided, a default of `resourcespawner` will be assumed

int **`min_range`** (Default 0)

The minimum range at which this will detect resources

int **`max_range`** (Default 2147483647)

The maximum range at which this will detect resources

int **`max_results`** (Default 64)

The maximum number of scan results that will be listed.

Object **`display_names`**

A map of display names to show. values must be Strings

## List of scanners

### Coordinate Scanner

Lists the exact coordinates of spawned structures in range.

### Direction Scanner

Lists the direction and/or distance to each spawned structure in range.

***
##### Configuration
resource scanners are optional; 
```
{
    // ...
    structure_scanners: [
        {
            // a structure scanner
        }
        {
            // another structure scanner
        }
    ]
    // ...
}
```