# Entity Food API

`EntityFoodData` provides a custom hunger system for non-player entities that mirrors vanilla's `FoodData`. It supports food level, saturation, exhaustion, natural regeneration, and starvation damage - all governed by the same game rules that control player hunger, plus a Lepidoptera-specific `doAnimalStarvation` rule.

## Implementing `HungryEntity`

Implement the `HungryEntity` interface on your entity class and hold an `EntityFoodData` instance:

```java
public class HungryWolf extends Wolf implements HungryEntity {

    private final EntityFoodData foodData = new EntityFoodData();

    @Override
    public EntityFoodData getFoodData() {
        return foodData;
    }

    @Override
    public void addExhaustion(float exhaustion) {
        foodData.addExhaustion(exhaustion);
    }

    @Override
    public void tick() {
        super.tick();
        foodData.tick(this);
    }

    @Override
    protected void defineSynchedData() {
        super.defineSynchedData();
    }

    @Override
    public void readAdditionalSaveData(CompoundTag tag) {
        super.readAdditionalSaveData(tag);
        foodData.readAdditionalSaveData(tag);
    }

    @Override
    public void addAdditionalSaveData(CompoundTag tag) {
        super.addAdditionalSaveData(tag);
        foodData.addAdditionalSaveData(tag);
    }
}
```

Alternatively, you can add the functionality via a Mixin:

```java
@Mixin(value = Wolf.class)
@Implements({
    @Interface(iface = HungryEntity.class, prefix="hungy$")
})
public abstract class WolfMixin extends TamableEntity {
    private WolfMixin(Level level) {
        super (level);
        NotInitializable.mixinClass(WolfMixin.class);
    }

    @Unique
    private final EntityFoodData hungryWolf$foodData = new EntityFoodData();

    @Intrinsic
    public EntityFoodData hungy$getFoodData() {
        return hungryWolf$foodData;
    }

    @Intrinsic
    public void hungy$addExhaustion(float exhaustion) {
        hungryWolf$foodData.addExhaustion(exhaustion);
    }

    @Inject(method = "tick()V", at = @At("TAIL"))
    public void hungryWolf$onTick(CallbackInfo ci) {
        hungryWolf$foodData.tick(this);
    }

    @Inject(method = "readAdditionalSaveData(Lnet/minecraft/nbt/CompoundTag;)V", at = @At("TAIL"))
    public void hungryWolf$onLoad(CallbackInfo ci, CompoundTag tag) {
        foodData.readAdditionalSaveData(tag);
    }

    @Inject(method = "addAdditionalSaveData(Lnet/minecraft/nbt/CompoundTag;)V", at = @At("TAIL"))
    public void hungryWolf$onSave(CallbackInfo ci, CompoundTag tag) {
        foodData.addAdditionalSaveData(tag);
    }
}
```

## Feeding the entity

Feed by explicit level and saturation values, or pass an `ItemStack` directly to read from its `FoodProperties` component:

```java
// Explicit values
entity.getFoodData().eat(4, 0.3f);

// From an ItemStack (reads DataComponents.FOOD automatically)
entity.getFoodData().eat(item, stack);
```

## EntityFoodData API

| Method | Description |
|---|---|
| `eat(int level, float saturation)` | Adds food level and saturation. Food is capped at 20; saturation is capped at the current food level. |
| `eat(Item, ItemStack)` | Reads `FoodProperties` from the stack's data components and calls `eat`. No-ops if the stack has no food component. |
| `tick(LivingEntity)` | Advances the hunger simulation one tick. Call from your entity's `tick()`. |
| `needsFood()` | Returns `true` if food level is below 20. |
| `getFoodLevel()` | Current food level (0–20). |
| `getLastFoodLevel()` | Food level as of the previous tick. |
| `getSaturationLevel()` | Current saturation. |
| `getExhaustionLevel()` | Current exhaustion (0–40). |
| `addExhaustion(float)` | Adds exhaustion directly. |
| `setFoodLevel(int)` | Forcibly sets the food level. |
| `setSaturation(float)` | Forcibly sets the saturation level. |
| `setExhaustion(float)` | Forcibly sets the exhaustion level. |
| `readAdditionalSaveData(CompoundTag)` | Deserializes food state from NBT. Call from your entity's `readAdditionalSaveData`. |
| `addAdditionalSaveData(CompoundTag)` | Serializes food state to NBT. Call from your entity's `addAdditionalSaveData`. |

## Tick behavior

Each tick:

1. If exhaustion exceeds 4.0, it is reduced by 4.0 and one point of saturation is consumed. If saturation is already zero and difficulty is not Peaceful, one food level is lost.
2. If `naturalRegeneration` is enabled and the entity is hurt:
   - At full food (20) with saturation remaining: heals up to 6/6 HP per 10 ticks (fast regen).
   - At food ≥ 18: heals 1 HP per 80 ticks (slow regen).
3. If food level is 0 and `doAnimalStarvation` is enabled, the entity takes 1 starvation damage every 80 ticks. Damage is only applied if health thresholds allow (matching vanilla player starvation rules per difficulty).

## The `doAnimalStarvation` game rule

Lepidoptera registers a boolean game rule `doAnimalStarvation` (default: `true`). When disabled, entities with `EntityFoodData` will never take starvation damage, even at food level 0. Toggle it in-game:

```
/gamerule doAnimalStarvation false
```
