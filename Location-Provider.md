Location providers provide an area a Resource Spawner may operate in, such as a cuboid, sphere, etc. Some location providers offer [Distributions](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Distribution), to allow generation bias towards certain areas

## Settings common to all location providers

String **`type` (Required)**<br>
Which location provider this is; should be a [namespaced ID](https://minecraft.fandom.com/wiki/Resource_location)<br>
If no namespace is provided, a default of `resourcespawner` will be assumed

int **`weight`** (Default 1)<br>
Determines the chance of this location provider being picked. Works like the weights in [Loot Tables](https://minecraft.fandom.com/wiki/Loot_table)

## Block
`resourcespawner:block`

Provides the location of a single block

int **`x` (Required)**<br>
The X coordinate of the block

int **`y` (Required)**<br>
The Y coordinate of the block

int **`z` (Required)**<br>
The Z coordinate of the block

## Square
`resourcespawner:square`

Provides random locations in a square around a point in the world

int **`x` (Required)**<br>
The X coordinate of the center of the square

int **`z` (Required)**<br>
The Z coordinate of the center of the square

int **`radius`** (default 0)<br>
The radius of the square, not including the center block (radius of 1 means 3x3, 2 means 5x5, etc.)

int **`min_y`** (default -2147483648)<br>
The minimum Y value of this cuboid. Locations will never be provided lower than the bottom of the world, so negative values are allowed

int **`max_y`** (default 2147483647)<br>
the maximum Y value of this cuboid. Locations will never be provided higher than the top of the world, so extremely large values are allowed

String **`vertical_distribution`** (default even)<br>
The vertical distribution to use. should be a namespaced id matching that of a [Distribution](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Distribution) (see **Distributions**)

String **`horizontal_distribution`** (default even)<br>
The horizontal distribution to use. should be a namespaced id matching that of a [Distribution](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Distribution)

## Circle
`resourcespawner:circle`

Provides random locations in a circle around a point in the world<br>
This has the same distribution as the Square Location provider, but discards any points outside the circle

int **`x` (Required)**<br>
The X coordinate of the center of the circle

int **`z` (Required)**<br>
The Z coordinate of the center of the circle

int **`radius`** (default 0)<br>
The radius of the circle

int **`min_y`** (default -2147483648)<br>
The minimum Y value of the cylinder. Locations will never be provided lower than the bottom of the world, so negative values are allowed

int **`max_y`** (default 2147483647)<br>
the maximum Y value of the cylinder. Locations will never be provided higher than the top of the world, so extremely large values are allowed

String **`vertical_distribution`** (default even)<br>
The vertical distribution to use. should be a namespaced id matching that of a Distribution (see **Distributions**)

String **`horizontal_distribution`** (default even)<br>
The horizontal distribution to use. should be a namespaced id matching that of a Distribution (see **Distributions**)

## Cuboid
`resourcespawner:cuboid`

Provides random locations from a given cuboid area

int **`min_x` (Required)**<br>
the minimum X value of the cuboid

int **`max_x` (Required)**<br>
the maximum X value of the cuboid

int **`min_y`** (default -2147483648)<br>
The minimum Y value of the cuboid. Locations will never be provided lower than the bottom of the world, so negative values are allowed

int **`max_y`** (default 2147483647)<br>
the maximum Y value of the cuboid. Locations will never be provided higher than the top of the world, so extremely large values are allowed

int **`min_z` (Required)**<br>
the minimum Z value of the cuboid

int **`max_z` (Required)**<br>
the maximum Z value of the cuboid

String **`x_distribution`** (default even)<br>
The distribution to use on the X axis. should be a namespaced id matching that of a Distribution (see **Distributions**)

String **`y_distribution`** (default even)<br>
The distribution to use on the Y axis. should be a namespaced id matching that of a Distribution (see **Distributions**)

String **`z_distribution`** (default even)<br>
The distribution to use on the Z axis. should be a namespaced id matching that of a Distribution (see **Distributions**)

## Surface
`resourcespawner:surface`

Provides random locations from the surface in a given square<br>
Initial locations are the highest solid block at each x/z value, as described in [World#GetHighestBlockAt](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/World.html#getHighestBlockAt(int,int))

int **`x` (Required)**<br>
The x coordinate of the center of the square

int **`z` (Required)**<br>
The z coordinate of the center of the square

int **`y_offset`** (Default 1)<br>
The height off the ground that is the location provided<br>
if set to 0, the ground block itself will be provided

int **`radius`** (Default 0)<br>
The radius of the square, not including the center block (radius of 1 means 3x3, 2 means 5x5, etc.)

String **`distribution`** (default even)<br>
The distribution to use. should be a namespaced id matching that of a Distribution (see **Distributions**)
***
## Configuration
Listed below is an example of each location provider.<br>
**All settings outside of the location providers are ommitted, see their respective pages for their formats!**
```js
{
    resource_spawners: [
        {
            location_providers: [
                {
                    //namespace not required for built-in stuff
                    type: block
                    weight: 1
                    //block coordinates
                    x: 42
                    y: 64
                    z: 9001
                }
                {
                   //namespace not required for built-in stuff
                   type: square 
                   weight: 1
                   //center X/Z coordinates
                   x: 42
                   z: 42
                   //offer a 500 block radius (1001x1001) square
                   radius: 500
                   // all locations above sea level
                   min_y: 64
                   // no locations higher than 1024
                   max_y: 1024
                   //use an even distribution for vertical distribution
                   vertical_distribution: even
                   //use a gaussian distribution for horizontal distribution
                   horizontal_distribution: gaussian
               }
               {
                   //namespace not required for built-in stuff
                   type: circle 
                   weight: 1
                   //center XZ coordinates
                   x: -64
                   z: 9001
                   //offer a 400 block radius circle
                   radius: 400
                   // all locations above y=0
                   min_y: 0
                   // no locations higher than 255
                   max_y: 255
                   //use a gaussian distribution for vertical distribution
                   vertical_distribution: gaussian 
                   //use an even distribution for horizontal distribution
                   horizontal_distribution: even 
               }
               {
                   //namespace not required for built-in stuff
                   type: cuboid 
                   weight: 1
                   //min coordinates
                   min_x: 64
                   min_y: 32
                   min_z: 2
                   //max coordinates
                   max_x: 128
                   max_y: 512
                   max_z: 9999
                   //use a gaussian distribution for the X axis
                   x_distribution: gaussian
                   //use an even distribution for the Y axis
                   y_distribution: even
                   //use an even distribution for the Z axis
                   z_distribution: even
               }
               {
                   //namespace not required for built-in stuff
                   type: surface
                   weight: 1
                   //Center XZ coordinates
                   x: 96
                   z: 1000000
                   //1000 block square radius (2001x2001)
                   radius: 1000
                   //use a gaussian distribution
                   distribution: gaussian
               }
            ]
        }
    ]
}