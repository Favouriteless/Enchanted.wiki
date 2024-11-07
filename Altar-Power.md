## Altar Power Explained
Altar power isn't given a clear explanation for players, and if you don't want to know how it works you should stop reading.

There are three factors to altar power; **providers**, **consumers**, and **upgrades**. The power an altar can provide and it's recharge rate is decided by providers and upgrades, while consumers are objects which remove power from an altar (e.g. distilleries, gold chalk).

---
### Power Providers
Power providers can be defined via a [Datapack](https://minecraft.wiki/w/Data_pack), every provider has a **power** (how much power it gives) and a **limit** (the maximum amount of this provider per altar) There are two forms of providers.
* **Block** - A specific block provides an amount of power. 
* **Tag** - Any block in a tag provides an amount of power.

All you have to do to create a new provider is create a single JSON file in the correct location for that type. The JSON format for power providers is also incredibly simple, an example for each is provided here:

<details>
<summary>Block</summary>

`data/YOUR_NAMESPACE/enchanted/altar/block/PROVIDER_NAME.json`
```json
{
  "block": "enchanted:belladonna",
  "power": 4,
  "limit": 20
}
```
</details>
<details>
<summary>Tag</summary>

`data/YOUR_NAMESPACE/enchanted/altar/tag/PROVIDER_NAME.json`
```json
{
  "tag": "enchanted:leaves",
  "power": 3,
  "limit": 100
}
```
</details>

---
### Altar Upgrades
An upgrade is a block which is placed directly on top of an altar to multiply the total power it holds, or increase the recharge rate. They're a little more complex to understand than power providers but still very simple to make. Make a JSON file at `data/YOUR_NAMESPACE/enchanted/altar/upgrade/UPGRADE_NAME.json` with the following properties:
```json
{
  "type": "enchanted:torch",
  "block": "minecraft:black_candle",
  "power": 0.0,
  "recharge": 1.0,
  "priority": 1
}
```
As you can see, each upgrade has 5 elements:
* **type** - The group this upgrade is a part of, only one upgrade from each group can be used on an altar (e.g. skulls, torches).
* **block** - The block used for this upgrade.
* **power** - The power multiplier for this upgrade. This is **ADDITIVE** with other upgrades.
* **recharge** - The recharge multiplier for this upgrade. This is **ADDITIVE** with other upgrades.
* **priority** - The priority of the upgrade within it's group. The upgrade with the highest priority will be used when more than one upgrade of the same type is present.

---
### Power Consumers (Mod Developer Only)
Power consumers have to be defined in code, details for this are in [[Altar Power (Modders)]]
