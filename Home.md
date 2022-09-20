## What ResourceSpawner does

Each cycle, each [Resource Spawner](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Resource-Spawner) will:

- If the structure limit is not met:
- Choose a [World Provider](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/World-Provider), and use it to pick a world.
- Choose a [Location Provider](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Location-Provider), and use it to pick a location.
- Choose a [Spawn Provider](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Spawn-Provider), and check a set of [Conditions](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Condition).
- If all conditions are met, use it to spawn something.

**[World Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/World-Provider)** provide a list of worlds a Resource Spawner may operate in.

**[Location Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Location-Provider)** provide an area a Resource Spawner may operate in, such as a cuboid, sphere, etc.
Some location providers offer Distributions, to allow generation bias towards certain areas

**[Spawn Providers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Spawn-Provider)** spawn something in the location, such as a structure or entity

**Structure Providers** are a special type of Spawn Provider that will spawn a structure. Since structure generation speed is limited, you can choose a [Structure Sorter](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Structure-Sorter) to define in what order the blocks will spawn or decay

Structure Providers allow you to schedule the structure to decay after a given amount of time. This time can be reset by [Triggers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Trigger)

**[Triggers](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Trigger)** will reset the timer on a structure provider when a specific event happens, such as a block being broken or a player moving nearby. Triggers can be set to reset the time to any value.

**[Conditions](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Condition)** check the area around a spawn for specific features before allowing it to continue.

**[Structure Scanners](https://github.com/ThizThizzyDizzy/resource-spawner/wiki/Structure-Scanner)** scan a large area around the player to find resource nodes with `/resourcespawner scan`<br>
All scanners are run in order.

## Commands

### `/resourcespawner help`
**Permission: resourcespawner.help**

Shows the ResourceSpawner command syntax
### `/resourcespawner scan`
**Permission: resourcespawner.scan**

Runs all Resource Scanners defined in the config
### `/resourcespawner debug [on|off]`
**Permission: resourcespawner.debug**

Enables or disables debug mode (sends TONS of info to the console)
### `/resourcespawner pause`
**Permission: resourcespawner.pause**

Pauses all resource spawners, preventing them from starting new tasks. (Pending tasks, such as a spawning structure, will still finish)
### `/resourcespawner resume`
**Permission: resourcespawner.resume**

Resumes resource spawners, allowing them to start tasks again
### `/resourcespawner tasks list`
**Permission: resourcespawner.tasks.list**

Lists all tasks currently active or pending for each resource spawner
### `/resourcespawner tasks monitor`
**Permission: resourcespawner.tasks.monitor**

Monitors tasks for all resource spawners; This will tell you when tasks finish, as well as when they take too long on a single step
### `/resourcespawner tasks finish-all`
**Permission: resourcespawner.tasks.finish**

Finishes all active or pending tasks for all resource spawners. **THIS WILL BIND THE SERVER UNTIL IT IS FINISHED**
### `/resourcespawner tasks cancel-all`
**Permission: resourcespawner.tasks.cancel**

Cancels all active or pending tasks for all resource spawners. **THIS MAY LEAVE DEBRIS FROM PARTIALLY SPAWNED STRUCTURES THAT WILL NOT DECAY**
### `/resourcespawner structures list`
**Permission: resourcespawner.structures.list**

Lists all spawned structures for all resource spawners
### `/resourcespawner structures decay`
**Permission: resourcespawner.structures.decay**

Starts decay for the nearest spawned structure
### `/resourcespawner structures decay-all`
**Permission: resourcespawner.structures.decay**

Starts decay for all structures for all resource spawners

## Plugin API

Plugins can register new World Providers, Location Providers, Spawn Providers, Conditions, Structure Sorters, Triggers, Distributions, and Structure Scanners by listening for the [`ResourceSpawnerInitializationEvent`](https://github.com/ThizThizzyDizzy/resource-spawner/blob/master/src/com/thizthizzydizzy/resourcespawner/ResourceSpawnerInitilizationEvent.java) and using its `register` methods.

For examples of these, see [ResourceSpawnerCore.java#L293](https://github.com/ThizThizzyDizzy/resource-spawner/blob/master/src/com/thizthizzydizzy/resourcespawner/ResourceSpawnerCore.java#L293)

*Note: Your plugin should use itself for the `NamespacedKey`, not ResourceSpawner*

***
## Configuration
ResourceSpawner uses [Hjson](https://hjson.github.io/) for its configuration to avoid the messiness of YAML, while still providing a reasonably user-friendly configuration file

The only required configuration element is the `resource_spawners` array. Each page has a configuration example showing how to use it
```js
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