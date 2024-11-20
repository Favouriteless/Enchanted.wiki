## Circle Magic Explained
Circle Magic in Enchanted (at least on the datapack side) has two major components; **Rite JSON** and **Shapes**. The former defines the inputs of a rite and the latter defines a pattern blocks can be in, which is used in the requirements of a rite JSON.

## Rite JSONs
As mentioned above, the Rite JSON specifies a type of rite with inputs, and a result, the only thing you need to create a rite will be the Rite JSON. In this example we construct a "crafting rite" which creates an item. All rite JSONs should be placed in `data/YOUR_NAMESPACE/enchanted/circle_magic/rite/myrite.json`.

### Item Inputs (Mandatory)
Input items are a **requirement** for a rite, chalk won't be able to match to the rite if there aren't any. Item inputs are specified in the `items` array, if any data components are provided, **partial matching** will be used, meaning the specified components must match, but other components are ignored. In this example, the broom MUST be called `hi`, but other components like enchantments are ignored.
```json
"items": [
    { "id": "enchanted:broom", "count": 1, "custom_name": "hi" }, // This is partially matched.
    { "id": "enchanted:flying_ointment", "count": 1 }
]
```
### Shape Inputs (Optional)
A shape is a pattern for blocks (e.g. a circle) used for further matching in rites. These can also be added via a datapack [(see below)](#shape-jsons). In the Rite JSON the `shapes` object specifies key value pairs with the key being the ID of the shape and the value being the ID of the block. Enchanted provides several shapes:
* `enchanted:small_circle`
* `enchanted:medium_circle`
* `enchanted:large_circle`
```json
"shapes": {
    "enchanted:small_circle": "enchanted:ritual_chalk",
    "enchanted:medium_circle": "enchanted:ritual_chalk"
}
```
### Entity Inputs (Optional)
Entities can also be added as inputs, but they aren't as specific as items or shapes. The `entities` object allows you to specify an EntityType id (key) and a count (value). For example, the below example requires two pigs.
```json
"entities": {
    "minecraft:pig": 2
}
```
### Power and Tick Power (Optional)
A rite can also specify an altar power requirement. The `power` field (defaults to 0) is used to specify an immediate, up-front power cost, while the `tick_power` field is used to specify an amount of power the rite consumes every tick, before running it's tick function. 

**NOTE:** Tick power doesn't do anything on rites which don't tick, e.g. item creation.
```json
"power": 2000,
"tick_power": 20
```

### Weather (Optional)
Rites can specify a certain weather condition as a requirement. Currently, the types Enchanted allows `clear`, `raining` and `thundering`.
```json
"weather": "thundering"
```

### Time Range (Optional)
Including a time range means the rite will only work between the given times (a day is 24000 ticks long). For example, a rite to run at night time could use the range `[13000, 23000]`
```json
"time": [13000, 23000]
```

### Rite Factories (Mandatory)
This is where the rite format starts to get interesting. A rite factory is the object which actually creates your rite ingame after the inputs have been matched, Enchanted provides a large variety of factories with varying inputs, these can be seen in [[Rite Factories (Datapack)]]. In this example, we're using `enchanted:create_item` as we're creating an item. A factory is specified in the Rite JSON as an Object containing a `type` and all of the fields that type requires.
```json
"factory": {
    "type": "enchanted:create_item",
    "items": [ { "id": "enchanted:attuned_stone_charged", "count": 1 } ]
    }
```
In this example, the `enchanted:create_item` factory will create a CreateItemRite which spawns one enchanted broomstick.

### Targets
Some rite factories require a **target** to function (e.g. curses). To give the factory a target, you just need to include any item with an `enchanted:entity_ref` data component in your inputs (e.g. taglock, blooded waystone). **You should NOT specify a value for the component, JUST PUT THE ITEM THERE.**

### Full Rite JSON Example
If you put all of the above sections together, you get the following Rite JSON:
```json
{
    "items": [
        { "id": "enchanted:broom", "count": 1, "custom_name": "hi" }, // This is partially matched.
        { "id": "enchanted:flying_ointment", "count": 1 }
    ],
    "shapes": {
        "enchanted:small_circle": "enchanted:ritual_chalk",
        "enchanted:medium_circle": "enchanted:medium_circle"
    },
    "entities": {
        "minecraft:pig": 2
    },
    "power": 2000,
    "weather": "thundering",
    "time": [13000, 23000],
    "factory": {
        "type": "enchanted:create_item",
        "items": [ { "id": "enchanted:attuned_stone_charged", "count": 1 } ]
    }
}
```
This JSON will create a rite which requires throwing a broom named `hi` and a flying ointment into a small and medium circle made from white chalk with two pigs and 2000 altar power. The rite must be performed at night in thundering weather. If those conditions are met it will create a CreateItemRite to spawn an enchanted broomstick.

## Shape JSONs
A shape JSON is (thankfully) much simpler than a Rite JSON and just has to specify a single array of strings to form a pattern. Shape JSONs should be located in `data/YOUR_NAMESPACE/enchanted/circle_magic/shape/myshape.json`
```json
[
  "  XXX  ",
  " XOOOX ",
  "XOOOOOX",
  "XOOOOOX",
  "XOOOOOX",
  " XOOOX ",
  "  XXX  "
]
```
This is the Shape JSON for `enchanted:small_circle`. An `X` means a block is present in that position, an `O` is an [Interior Point](#interior-points) and a space means there is no block. All shapes must be **square** and of an **odd width**. It is also recommended that shapes have 4-way symmetry as chalk doesn't try to rotate them when matching.

### Interior Points
Shapes have a list of "interior" points which define the blocks which count as "inside" the circle. This is rarely used but some rite factories such as `enchanted:transpose_blocks` might want this.