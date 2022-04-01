Resource Spawners spawn objects from [Spawn Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Spawn-Provider) at locations defined by [Location Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Location-Provider) and [World Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/World-Provider)

## Settings

String **`name` (Required)**<br>
The name of the resource spawner, used for saving/loading and for debugging. Must be unique

Array **`world_providers`**<br>
Each spawn, a world provider will be randomly chosen from this list<br>
Although not required, the resource spawner will do nothing if this is not present

Array **`location_providers`**<br>
Each spawn, a location provider will be randomly chosen from this list<br>
Although not required, this resource spawner will do nothing if this is not present

Array **`spawn_providers`**<br>
Each spawn, a spawn provider will be randomly chosen from this list<br>
Although not required, this resource spawner will do nothing if this is not present

int **`limit`** (Default 1)<br>
The maximum number of structures this resource spawner can have active at a time. Set to -1 to disable the limit, but be very careful if you do to avoid runaway generation!<br>
**This only counts Structures, not other spawn types!**

int **`spawn_delay`** (Default 0)<br>
The minimum delay, in ticks, between spawns. (This is the time from the beginning of one spawn to the beginning of the next, although there cannot be multiple things spawning at the same time in one resource spawner)

int **`tick_interval`** (Default 1)<br>
The interval, in ticks, at which this resource spawner runs. This is useful if you don't want it running every tick. (This will decrease the resolution of all underlying delays; ex. if you set this to 1 minute, delays will be effectively rounded up to the nearest minute)<br>

long **`max_tick_time`** (Default 5_000_000 (5ms, or 10% of a tick))<br>
The maximum time, in nanoseconds, this resource spawner may spend on a task in one tick. (Resolution is not perfect; see [System#nanoTime()](https://docs.oracle.com/javase/8/docs/api/java/lang/System.html#nanoTime()) if you're interested in why)
***
## Configuration
**All settings outside of the resource spawner are ommitted, see their respective pages for their formats!**

```
{
    resource_spawners: [
        {
            name: example
            world_providers: [
            ]
            location_providers: [
            ]
            spawn_providers: [
            ]
            //spawn no more than 10 structures
            limit: 10
            //spawn structures every minute (1200 ticks)
            spawn_delay: 1200
            //tick every 10 seconds (200 ticks)
            tick_interval: 200
            //limit to 1 millisecond of processing per tick (1,000,000 nanoseconds)
            max_tick_time: 1_000_000
        }
    ]
}
```