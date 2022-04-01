Triggers will reset the decay timer on a structure provider when a specific event happens, such as a block being broken or a player moving nearby. Triggers can be set to reset the time to any value.

## Common settings

String **`trigger` (Required)**<br>
Which trigger this is; should be a [namespaced ID](https://minecraft.fandom.com/wiki/Resource_location)<br>
If no namespace is provided, a default of `resourcespawner` will be assumed

Array **`conditions`**<br>
A list of Conditions that must be met for this trigger to activate. See **Conditions** for more details

## Block Broken
`resourcespawner:block_broken`

Triggers when one of a structure's blocks is broken

List **`blocks`**<br>
A list of blocks to trigger for. If not provided, this will trigger for all blocks.<br>
Each entry must be a string, which can match a block name or block tag (ex. #minecraft:fences)

## Timer
`resourcespawner:timer`

Triggers at regular intervals

int **`interval` (Required)**<br>
How often to trigger, in ticks

***
## Configuration
Listed below is an example of each trigger.
**All settings outside of the triggers are ommitted, see their respective pages for their formats!**
```js
{
    resource_spawners: [
        {
            spawn_providers: [
                {
                    decay: {
                        reset_triggers: [
                            {
                                //namespace not required for built-in stuff
                                trigger: block_broken
                                blocks: [
                                    //A list of blocks or block tags
                                    stone
                                    iron_ore
                                    light_blue_glazed_terracotta
                                    "#minecraft:fences"
                                ]
                            }
                            {
                                //namespace not required for built-in stuff
                                trigger: timer
                                //trigger every second
                                interval: 20
                                //timer is intended for use with conditions
                                conditions: [
                                ]
                            }
                        ]
                    }
                 }
             ]
         }
    ]
}
