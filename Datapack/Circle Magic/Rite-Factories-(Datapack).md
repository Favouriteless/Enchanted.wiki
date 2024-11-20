# Pre-existing Rite Factories
Enchanted has a number of rite factories built in for use in it's own rites, as well as a few extra ones I thought might be useful for modpack or datapack developers. All of them are listed below as well as their mandatory and optional inputs.

## Documentation format
The factories on this page are all laid out in the same format with the name/ID of the factory and it's arguments. If an argument is listed as **(mandatory)**, the datapack will fail to load if it isn't set. If it is listed as **(optional)**, Enchanted will use a default value if it isn't set.

Some factories may also specify additional requirements directly underneath their ID such as requiring a target, a specific item input or weather.

## RiteTargetingType
Some factories have a "targeting type" used to determine how they choose their target. The following types are available:

* `default` - The default targeting for the factory, each factory will be different. 
* `location` - Uses a location-bound input item (e.g. bound waystone), see [Create Location-Bound Item](#create-location-bound-item-enchantedlocation_bound_create_item) for details.
* `entity` - Uses an entity-bound input item (e.g. taglock), see [Create Entity-Bound Item](#create-entity-bound-item-enchantedentity_bound_create_item) for details.

# Item Creation and Processing
Item creation rites are used (obviously) to create an item, this may or may not be based on the inputs depending on the factory used. All RiteTypes using factories in this category will automatically get JEI compatability.

## Create Item (`enchanted:create_item`)

The create item factory is used to spawn a list of items immediately upon starting the rite, the rite will then remove itself.

### items (ItemStack array, mandatory)
The list of the items to be spawned by this rite, supports data components.

## Create Location-Bound Item (`enchanted:location_bound_create_item`)

Creates a list of items, where the `enchanted:level_key` and `enchanted:block_pos` components on the items are set to the current dimension and position of the rite. (Used for bound waystones, for example).

### items (ItemStack array, mandatory)
The list of the items to be spawned by this rite, supports data components.

## Create Entity-Bound Item (`enchanted:entity_bound_create_item`)
**Conditions: requires target**

Similar to create item, create entity bound item will spawn it's listed items, but it will also set their `enchanted:entity_ref` data component to match the target of the rite. The target must be online or loaded (e.g for blooded waystones).

### items (ItemStack array, mandatory)
The list of the items to be spawned by this rite, supports data components.

## Duplicate Item (`enchanted:duplicate_item`)
Takes a specified item  (does not match components) from the inputs used to cast it and duplicate it as the result, copying all data components. For example, this is used for duplicating waystones.

### item (ResourceLocation, mandatory)
The ID of the item to duplicate. (e.g. `minecraft:dirt`)

### count (Integer, optional)
The number of `item` which should be outputted. Defaults to 2.

## Broiling (`enchanted:broiling`)
Cook food items (defined by the `enchanted:raw_foods` tag) within the circle, with a chance to burn them and create charcoal. Not all burned items will produce a charcoal.

### burn_chance (Double, optional)
The chance for any   given food item to burn. Defaults to 0.3.

# Curses
The curses category contains factories used to either apply or remove curses. There's only two of them, I have no idea why I made this a category.

## Apply Curse (`enchanted:apply_curse`)
**Conditions: requires target**

 Apply a curse to the target player, the level of the curse will be calculated from the caster's familiar type (if they have one) and coven (if they have one).

### curse (ResourceLocation, mandatory)
The ID of the curse. Existing ones provided by Enchanted are:

* `enchanted:misfortune`
* `enchanted:overheating`
* `enchanted:sinkng`

## Remove Curse (`enchanted:remove_curse`)
**Conditions: requires target**

 Attempt to remove a curse from the target. The level of the attempt will be calculated from the caster's familiar and coven (same as apply curse). If the level of removal is equal to the level of the curse, it will ALWAYS be removed, but if the removal level is lower than the curse level, it becomes increasingly more unlikely to be removed. If the removal fails, the level of the curse will be raised by one.

### curse (ResourceLocation, mandatory)
The ID of the curse. See [Apply Curse](#apply-curse-requires-target) for the curse types.

# Transposition, Summoning and "Teleportation"
Factories in this category are used to swap the location of two objects (teleportation is just swapping something with air). Typically, transposition refers to moving something **from** the circle to a location while summoning means the inverse; moving something **to** the cicle.

## Transpose Caster (`enchanted:transpose_caster`)
Transposes the caster of the rite to the target location which can be defined several ways (see target argument).

### target (RiteTargetingType, optional)
The target location for the caster to be transposed to. `default` will use `location` instead.

## Summon Entity (`enchanted:summon_entity`)
**Conditions: requires target**

Summon an entity, teleporting them to the center of the circle. The target must either be online or in loaded chunks.

## Transpose Blocks (`enchanted:transpose_blocks`)
Break all blocks matching a tag underneath the circle and transpose their drops to the center of the circle. The size of the area will match the **interior points** (see [[Circle Magic (Datapack)]]) of all shapes used in the rite.

### tag (ResourceLocation, mandatory)
The tag used to match blocks under the circle, without the `#`. e.g. `minecraft:iron_ores`.

### tool (ItemStack, optional)
The tool used to break the blocks the rite hits, for stack sensitive context like silk touch or fortune.

## Summon Familiar (`enchanted:summon_familiar`)
**Conditions: caster must have a familiar**

Summon the caster's familiar to the circle, even if they are in an unloaded chunk or dismissed.

# Barriers and Entity Interaction
Entity interactions are used to (clearly) interact with entities around the rite to do a variety of things such as trapping, warding, creating barriers etc.

## Sanctity (`enchanted:sanctity`)
Create a circle around the rite which prevents entities with the `enchanted:monsters` tag from entering it. Entities entering from the top or bottom of the circle will be pushed out when they get within range.

## Imprisonment (`enchanted:imprisonment`)
Traps entities with the `enchanted:monsters` tag within the circle, preventing them from leaving.

## Protection (`enchanted:protection`)
Creates a solid barrier around the target location which prevents all entities from passing through it. Players may pass while sneaking if blocking is disabled.

### target (RiteTargetingType, optional)
The location to create a barrier around. `default` will use the position of the rite.

### radius (Integer, mandatory)
The radius of the barrier created.

### duration (Integer, optional)
The duration of the barrier (in ticks). If one isn't specified, the barrier will last indefinitely.

### blocks_players (Boolean, optional)
If true, sneaking players will not be allowed to pass through the barrier. Defaults to false.

# World Altering
World alteration factories create rites which change the world in some way-- for example creating forests or dead zones, changing biomes and altering the weather.

## Total Eclipse (`enchanted:total_eclipse`)
Sets the level to night time. That's it, nothing else and it has no other inputs.

## Sky's Wrath (`enchanted:sky_wrath`)
Summons lightning around the target location and sets the level's weather to thundering.

### target (RiteTargetingType, optional)
`default` will use the location of the rite.

## Forest (`enchanted:forest`)
**Conditions: a sapling must be thrown into the circle as well**

Creates a forest around the circle using a given sapling.

### radius (Integer, mandatory)
The radius of the forest created.

### spacing (Integer, mandatory)
The average space in blocks between each tree. Trees will have some random variation based on this distance too.

## Fertility (`enchanted:fertility`)
Cure zombie villagers around the circle and bonemeal any bonemealable blocks.

### radius (Integer, mandatory)
The radius the rite should work in.

### bonemeal_chance (Double, optional)
The chance for any given bonemealable block to actually be bonemealed. Defaults to 0.04.

## Blight (`enchanted:blight`)
Kill the area around the rite, giving random negative effects to entities and turning villagers into zombies. Blocks with the `enchanted:blight_decayable_blocks` tag will decay into random blocks from the `enchanted:blight_decay_blocks` tag while blocks with the `enchanted:blight_decayable_plants` tag will decay into dead shrubs. Random effects will be picked from the `enchanted:blight_effects` tag.

### radius (Integer, mandatory)
The radius the rite should work in.

### decay_chance (Double, optional)
The chance for any given decayable bock to decay. Defaults to 0.3.

### zombie_chance (Double, optional)
The chance for any given villager to get zombified. Defaults to 0.3.

# Binding
Binding rites are used to bind two or more objects together, for example to bind a familiar to a player or to bind chalk circles to a talisman.

## Bind Familiar (`enchanted:bind_familiar`)
**Conditions: requires a tamed animal**

Bind a tamed animal to the caster of the rite, the animal must have a valid familiar type (currently just `minecraft:cat`) and be tamed by the caster. The tamed animal must be within the bounds of the largest shape in the rite.

## Bind Talisman (`enchanted:bind_talisman`)
Creates a circle talisman containing the chalk circles used to cast the rite and removes the circles from the level. The output is a NEW item, meaning talismans used as inputs will essentially be overwritten.

# Miscellaneous or Special
Miscellaneous or special factories are for rites which don't fit under the other categories, most of these are aimed towards pack devs or are used for oddball rites.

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