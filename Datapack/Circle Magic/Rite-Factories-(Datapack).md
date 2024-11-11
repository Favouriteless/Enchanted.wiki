# Pre-existing Rite Factories
Enchanted has a number of rite factories built in for use in it's own rites, as well as a few extra ones I thought might be useful for modpack or datapack developers. All of them are listed below as well as their mandatory and optional inputs.

## Create Item

The `enchanted:create_item` factory is used to spawn a list of items immediately upon creating the rite, the rite will then remove itself.

### items (ItemStack array, mandatory)
The list of the items to be spawned by this rite, supports data components.

## Location-Bound Create Item

Similarly to [Create Item](#create-item), `enchanted:location_bound_create_item` creates a list of items, but it will also set the `enchanted:level_key` and `enchanted:block_pos` keys on the items to the current dimension and position of the rite. (Used for waystones, for example).

### items (ItemStack array, mandatory)
The list of the items to be spawned by this rite, supports data components.

## Entity-Bound Create Item (Requires Target)
Yet another item creation rite, `enchanted:entity_bound_create_item` will spawn it's listed items and set their `enchanted:entity_ref` data component to match the target of the rite. The target must be online.

### items (ItemStack array, mandatory)
The list of the items to be spawned by this rite, supports data components.

## Duplicate Item
`enchanted:duplicate_item` will take a specified item from the inputs used to cast it and duplicate it as the result, copying all data components. For example, this is used for duplicating waystones.

### item (ResourceLocation, mandatory)
The ID of the item to duplicate.

### count (Integer, optional)
The number of `item` which should be outputted. Defaults to 2.

## Command
The `enchanted:command` factory allows you to run lists of commands in sequence with a delay between them. You can do a lot with this but if you're making a lot of these it is recommended to just make an add-on mod instead.

### commands (String array array, mandatory)
An array of string arrays specifying the commands to run at each step. Using `@target` in a command will replace it with the player the rite is targetting, `@caster` will be replaced with the player casting the rite.
```json
"commands": [
    ["execute at @target run summon minecraft:lightning_bolt", "kill @target"]
]
```

### delay (Integer, optional)
A delay (in ticks) between each step (each array in commands) of commands. For example, a delay of 20 would wait one second between each list. Defaults to 0.

## Apply Curse (Requires Target)
`enchanted:apply_curse` is used to apply a curse to the target player, the level of the curse will be calculated from the caster's familiar type (if they have one) and coven (if they have one).

### curse (ResourceLocation, mandatory)
The ID of the curse. Existing ones provided by Enchanted are:

* `enchanted:misfortune`
* `enchanted:overheating`
* `enchanted:sinkng`

## Remove Curse (Requires Target)
`enchanted:remove_curse` will attempt to remove a curse from the target. The level of the attempt will be calculated from the caster's familiar and coven (same as apply curse). If the level of removal is equal to the level of the curse, it will ALWAYS be removed, but if the removal level is lower than the curse level, it becomes increasingly more unlikely to be removed. If the removal fails, the level of the curse will be raised by one.

### curse (ResourceLocation, mandatory)
The ID of the curse. See [Apply Curse](#apply-curse-requires-target) for the curse types.

## Total Eclipse

`enchanted:total_eclipse` sets the level to night time. That's it, nothing else and it has no other inputs.

