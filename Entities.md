# Entity Food API

`EntityFoodData` provides a hunger system for non-player entities that mirrors vanilla's `FoodData`. It supports food level, saturation, exhaustion, natural regeneration, and starvation damage - all governed by the same game rules that control player hunger, plus a Lepidoptera-specific `doAnimalStarvation` rule.

Lepidoptera injects hunger onto **every** `LivingEntity` automatically. The `EntityFoodData` instance is always present and accessible, but it is only ticked (and persisted to NBT) for entity types that have been registered.

## Registering your entity

There are three equivalent ways to enroll an entity type in the hunger system:

### By entity type (Java)

```java
HungryEntityRegistry.register(EntityType.WOLF);
```

Takes effect immediately. Subsequent calls for an already-registered type are silently ignored.

### By tag (Java)

```java
HungryEntityRegistry.register(MyModTags.MY_HUNGRY_ANIMALS);
```

The tag is resolved to concrete entity types on server data load and on `/reload`.

### By datapack tag

Add your entity type to `lepidoptera_api:ticks_food` in your datapack or mod:

```json
// data/lepidoptera_api/tags/entity_type/ticks_food.json
{
  "replace": false,
  "values": [
    "minecraft:wolf"
  ]
}
```

All three approaches are equivalent at runtime.

### Unregistering

```java
HungryEntityRegistry.unregister(EntityType.WOLF);           // direct type
HungryEntityRegistry.unregister(MyModTags.MY_HUNGRY_ANIMALS); // tag
```

Unregistering a direct type takes effect immediately, however if the entity is populated by a tag, you will have to unregister it again after `/reload`. When unregistering a tag, entities resolved from that tag remain active until the next server data load or `/reload`. The `lepidoptera_api:ticks_food` tag cannot be unregistered.

## Accessing food data

`LivingEntityExtensions` is mixed into every `LivingEntity`. Use the static cast helper to access it:

```java
LivingEntityExtensions ext = LivingEntityExtensions.cast(entity);

EntityFoodData foodData = ext.getFoodData();
ext.addExhaustion(0.1f);
```

All methods are available on every `LivingEntity`, but `EntityFoodData` only advances each tick for registered entity types.

## Feeding the entity

Use `LivingEntityExtensions.eat(ItemStack)` for player-driven interactions:

```java
boolean ate = LivingEntityExtensions.cast(entity).eat(itemStack);
```

- Checks `needsFood()` first - returns `false` immediately if the entity is already full.
- Reads the item's `DataComponents.FOOD` component and delegates to `EntityFoodData.eat(ItemStack)`.
- Returns `true` if the food was consumed, `false` if the entity was full or the item has no food component.
- Subclasses may override it to restrict which items are accepted (e.g. only an entity's favourite foods).

To feed explicit values regardless of hunger state, call `EntityFoodData` directly:

```java
entity.getFoodData().eat(4, 0.3f);         // explicit food + saturation
entity.getFoodData().eat(itemStack);       // reads from FOOD component; no hunger check
```

> **Prefer `LivingEntityExtensions.eat()` for most use cases.** Direct `EntityFoodData` calls bypass the hunger check and any overriding entity logic, such as `Animal.isFood(ItemStack)` checks.

### Automatic feeding interaction

For `Animal` subclasses, Lepidoptera's `AnimalMixin` intercepts the player right-click interaction. When a player holds an item that passes `isFood()` and the entity is registered in `HungryEntityRegistry`:

1. `LivingEntityExtensions.eat(itemStack)` is called. If it returns `true` (entity was hungry and accepted the item), the item is consumed from the player's hand.
2. Vanilla breeding and baby-aging are bypassed for this interaction - the entity ate instead of breeding / aging.
3. `HAPPY_VILLAGER` particles trickle from the entity, matching the display of the "forced aging" particles from a baby animal.

Unregistered entities behave exactly as in vanilla.

## `EntityFoodData` API

| Method | Description |
|---|---|
| `eat(int level, float saturation)` | Adds food level and saturation directly. Food is capped at 20; saturation is capped at the current food level. |
| `eat(ItemStack)` | Reads `FoodProperties` from the stack's `DataComponents.FOOD` component and calls `eat`. Returns `false` if the stack has no food component. |
| `tick(LivingEntity)` | Advances the hunger simulation one tick. Called automatically for registered entity types. |
| `needsFood()` | Returns `true` if food level is below 20. |
| `getFoodLevel()` | Current food level (0–20). |
| `getLastFoodLevel()` | Food level as of the previous tick. |
| `getSaturationLevel()` | Current saturation. |
| `getExhaustionLevel()` | Current exhaustion (0–40). |
| `addExhaustion(float)` | Adds exhaustion directly. |
| `setFoodLevel(int)` | Forcibly sets the food level. |
| `setSaturation(float)` | Forcibly sets the saturation level. |
| `setExhaustion(float)` | Forcibly sets the exhaustion level. |
| `readAdditionalSaveData(CompoundTag)` | Deserializes food state from NBT. Called automatically for registered entity types. |
| `addAdditionalSaveData(CompoundTag)` | Serializes food state to NBT. Called automatically for registered entity types. |

## Tick behavior

Each tick:

1. If exhaustion exceeds 4.0, it is reduced by 4.0 and one point of saturation is consumed. If saturation is already zero and difficulty is not Peaceful, one food level is lost.
2. If `naturalRegeneration` is enabled and the entity is hurt:
   - At full food (20) with saturation remaining: heals up to 6 HP per 10 ticks (fast regen).
   - At food ≥ 18: heals 1 HP per 80 ticks (slow regen).
3. If food level is 0, the entity takes 1 starvation damage every 80 ticks down to the minimum health for the current difficulty. Entities will only starve to death if the optional `doAnimalStarvation` gamerule is enabled.

## The `doAnimalStarvation` game rule

Lepidoptera registers a boolean game rule `doAnimalStarvation` (default: `false`). When enabled, entities with a ticking `EntityFoodData` can starve to death, whereas when it is disabled they will be left with a minimum of half a heart on difficulties which normally induce starvation. Toggle it in-game:

```
/gamerule doAnimalStarvation true
```
---

# `TamableAnimalExtensions`

`TamableAnimalExtensions` is mixed into `TamableAnimal` and exposes its packed bit-flag entity data. Use it from mixins targeting `TamableAnimal` subclasses:

```java
TamableAnimalExtensions ext = TamableAnimalExtensions.cast(tamableAnimal);
boolean isSitting = ext.getFlag(1);   // bit index varies by entity type
ext.setFlag(1, true);
```

The flag bit indices are entity-type-specific - consult the vanilla source for the entity you are targeting. This interface does not define what each bit means; it only provides the accessor.
