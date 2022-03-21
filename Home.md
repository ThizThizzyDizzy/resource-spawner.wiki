# Welcome to the ResourceSpawner wiki!

# WIKI IS UNDER CONSTRUCTION

## What ResourceSpawner does

Each cycle, each [Resource Spawner](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Resource-Spawner) will:

- If the structure limit is not met:
- Choose a [World Provider](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/World-Provider), and use it to pick a world.
- Choose a [https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Location-Provider](Location Provider), and use it to pick a location.
- Choose a [Spawn Provider](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Spawn-Provider), and check a set of [Conditions](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Condition).
- If all conditions are met, use it to spawn something.
### [World Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/World-Provider)
World providers provide a list of worlds a Resource Spawner may operate in.
### [Location Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Location-Provider)
Location providers provide an area a Resource Spawner may operate in, such as a cuboid, sphere, etc.
Some location providers offer Distributions, to allow generation bias towards certain areas
### [Spawn Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Spawn-Provider)
Spawn providers spawn something in the location, such as a structure or entity
#### Structure Providers
Structure Providers are a special type of Spawn Provider that will spawn a structure. Since structure generation speed is limited, you can choose a [Structure Sorter](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Structure-Sorter) to define in what order the blocks will spawn or decay

Structure Providers allow you to schedule the structure to decay after a given amount of time. This time can be reset by [Triggers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Trigger)
#### [Triggers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Trigger)
Triggers will reset the timer on a structure provider when a specific event happens, such as a block being broken or a player moving nearby. Triggers can be set to reset the time to any value.
### [Conditions](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Condition)
Conditions check the area around a spawn for specific features before allowing it to continue.

## [Structure Scanners](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Structure-Scanner)
Scanners scan a large area around the player to find resource nodes with `/resourcespawner scan`<br>
All scanners are run in order.

## Lag-free
All significant actions in ResourceSpawner, from scanning a large area to spawning a single entity, are limited to spend no more than a given amount of time per tick. This is configurable, in nanoseconds, for each resource spawner
In addition, resource spawners can be set to only tick at specific intervals

## Extensive Plugin API

Plugins can register new World Providers, Location Providers, Spawn Providers, Conditions, Structure Sorters, Triggers, Distributions, and Structure Scanners by listening for the [`ResourceSpawnerInitializationEvent`](https://github.com/ThizThizzyDizzy/resource-spawner/blob/master/src/com/thizthizzydizzy/resourcespawner/ResourceSpawnerInitilizationEvent.java) and using its `register` methods.

For examples of these, see the [Source Code](https://github.com/ThizThizzyDizzy/resource-spawner/blob/master/src/com/thizthizzydizzy/resourcespawner/ResourceSpawnerCore.java#L293)

*Note: Your plugin should use itself for the `NamespacedKey`, not ResourceSpawner*

## [Hjson](https://hjson.github.io/) Configuration
ResourceSpawner uses Hjson for its configuration to avoid the messiness of YAML, while still providing a reasonably user-friendly configuration file
***
#### Configuration
The only required configuration element is the `resource_spawners` array. Each page has a configuration example showing how to use it
```
{
    //this line is optional, but set it to true to enable an excessive amount of console output for debugging (This may slow down the plugin)
    debug: false
    resource_spawners: [
        {
            //a resource spawner
        }
        {
            //another resource spawner
        }
    ]
}
```