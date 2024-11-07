## Power Interfaces
Enchanted's API provides you with two interfaces for allowing a `BlockEntity` to either consume or provide power-- `IPowerConsumer` and `IPowerProvider`. Using these interfaces on a surface level is very easy, but you can obviously do a lot more with them if you want.

---
### IPowerConsumer
If a `BlockEntity` implements `IPowerConsumer`, Altars and other power providers should automatically provide their positions to the consumer's `IPowerPosHolder` (see JavaDocs). Enchanted provides `SimplePowerPosHolder` where provider positions are sorted by proximity, and a helper method `PowerHelper#tryGetPowerProvider` which automatically removes invalid positions. There isn't really much to say about this, it's as simple as it looks. Here's an example of a very basic power consumer:
```java
public class PowerConsumingBlockEntity extends BlockEntity implements IPowerConsumer {

	private final SimplePowerPosHolder posHolder;

	public PowerConsumingBlockEntity(BlockPos pos, BlockState state) {
		super(ModBlockEntityTypes.POWER_CONSUMING.get(), pos, state);
		this.posHolder = new SimplePowerPosHolder(pos);
	}

	public static void serverTick(Level level, BlockPos pos, BlockState state, PowerConsumingBlockEntity be) {
        IPowerProvider provider = PowerHelper.tryGetPowerProvider(level, be.posHolder);
        provider.tryConsume(30); // Try to consume 30 power every tick
	}

	@Override
	public void saveAdditional(CompoundTag tag, Provider registries) {
		tag.put("posHolder", posHolder.serialize());
	}

	@Override
	public void loadAdditional(CompoundTag tag, Provider registries) {
        posHolder.deserialize(tag.getCompound("posHolder"));
	}

	@Override
	public IPowerPosHolder getPosHolder() {
		return posHolder;
	}
}

```
---
### IPowerProvider
Power providers are a little more involved than consumers. The `IPowerProvider` interface only specifies a single method for consumers to call, but they also need to provide their position to relevant consumers whenever they are placed or a consumer is placed. Typically, this is done via the [StateObserver](https://github.com/Favouriteless/StateObserver) library. `AltarBlockEntity` and `AltarStateObserver` are good examples of how a provider could be implemented.