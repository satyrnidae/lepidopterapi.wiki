# Depleted Alembic

The Depleted Alembic (`lepidoptera_api:depleted_alembic`) is the spent form of the [[Alchemical Alembic|Items#Alchemical-Alembic]]. It is produced when the Alchemical Alembic breaks during a crafting recipe or exhausts itself as furnace fuel. It must be recharged by crafting it into a new Alchemical Alembic.

## Crafting

```
[N]  [I]  [ ]
[ ]  [B]  [ ]
[I]  [ ]  [I]
```

`N` = Iron Nugget, `I` = Iron Ingot, `B` = Glass Bottle

Stack size: 16 (stackable unlike the Alchemical Alembic).

## Equipment slot

The Depleted Alembic is registered to the `HEAD` slot, controlled by the same `alchemicalAlembicCanShiftClick` config option as the Alchemical Alembic.

---

# Alchemical Alembic

![Alchemical Alembic](https://github.com/user-attachments/assets/bc932801-d0ff-44f0-b6f1-e8f087fb40b8)

The Alchemical Alembic (`lepidoptera_api:alchemical_alembic`) is a **test item** bundled with Lepidoptera API. It exists solely to provide a concrete, playable item for verifying the breakable crafting, furnace fuel damage, and equipment registry features at runtime. It is not intended as gameplay content.

It is the charged form of the [[Depleted Alembic|Items#Depleted-Alembic]]. When it breaks - either during a crafting recipe or as furnace fuel - it yields a Depleted Alembic that must be recharged.

## Crafting

Shapeless recipe. Ingredients:

- 1 × [[Depleted Alembic|Items#Depleted-Alembic]]
- 1 × Any Soul Fire Base Block (tag `minecraft:soul_fire_base_blocks`, e.g. Soul Soil, Soul Sand)
- 1 × Any Candle (tag `minecraft:candles`)
- 1 × Glowstone Dust
- 1 × Blaze Powder

Result: 1 × Alchemical Alembic

## Properties

| Property | Value |
|----------|-------|
| ID | `lepidoptera_api:alchemical_alembic` |
| Durability | 5 |
| Crafting remainder | Itself (damaged); **Depleted Alembic** when fully broken |
| Fuel remainder | Itself (damaged, 2 per use); **Depleted Alembic** when fully broken |
| Repairable | No - blocked by `Repairable.preventRepair()` |
| Equipment slot | `HEAD` |
| Fuel burn time | 200 ticks (1 smelt) per use |

## Breakable crafting recipes

The alembic participates in five test recipes using the breakable recipe types. After each craft the alembic is returned to the crafting grid with additional damage. When the alembic's durability reaches zero it is replaced by a **Depleted Alembic** instead of disappearing.

| Recipe | Type | Damage | Ingredients | Result |
|--------|------|--------|-------------|--------|
| Gold from Iron | Shapeless | 1 | Alembic + Iron Ingot | Gold Ingot |
| Gold from Coal | Shapeless | 3 | Alembic + Coal | Gold Ingot |
| Gold from Emerald | Shapeless | 0 | Alembic + Emerald | Gold Ingot |
| Gunpowder | Shaped | 1 | Soul Sand cross + Alembic center | Gunpowder |
| Diamond | Shaped | `Short.MAX_VALUE` | Coal ×8 surrounding Alembic | Diamond |

The Diamond recipe always breaks a non-fresh alembic (and a fresh one too, since `Short.MAX_VALUE` far exceeds the 5-point durability). It is purely a stress test for the depletion path.

### Gunpowder recipe pattern

```
[ ]  [S]  [ ]
[S]  [A]  [S]
[ ]  [S]  [ ]
```

`S` = Soul Sand, `A` = Alchemical Alembic

### Diamond recipe pattern

```
[C]  [C]  [C]
[C]  [A]  [C]
[C]  [C]  [C]
```

`C` = Coal, `A` = Alchemical Alembic

See [[Breakable Shaped Recipe|Items#Breakable-Shaped-Recipe]] and [[Breakable Shapeless Recipe|Items#Breakable-Shapeless-Recipe]] for the recipe types.

## Furnace fuel

Placing the alembic in the furnace fuel slot burns for 200 ticks (1 smelt). The `Furnace-Fuel-Damage` mixin applies **2 damage** after each use. After 2–3 uses (depending on remaining durability) the item breaks and a **Depleted Alembic** is placed in the fuel slot instead of nothing.

## Creative tab

The alembic appears in the **Tools & Utilities** tab of the Creative inventory. This can be suppressed via the `showAlembicInCreativeTabs` config option.

## Equipment slot

When right-clicked, the alembic auto-equips to the `HEAD` slot via the [[Equipment Registry|Items#Equipment-API]]. This exercises the per-platform mixin hooks on Fabric, NeoForge, and Quilt.

Shift-clicking from the hotbar or inventory also equips it directly, controlled by the `alchemicalAlembicCanShiftClick` config option (default: `true`).

## Config options

| Option | Default | Description |
|--------|---------|-------------|
| `enableAlchemicalAlembicRecipes` | `true` | Loads the breakable alembic crafting recipes. Requires a server restart or `/reload`. Synced to clients on join. |
| `alchemicalAlembicCanShiftClick` | `true` | Allows shift-click equip to the `HEAD` slot for both alembic items. Requires a server restart. Synced to clients on join. |
| `showAlembicInCreativeTabs` | `true` | Shows both alembic items in the Creative menu's Tools & Utilities tab. |

---

# Breakable Recipes

## BreakableShapedRecipe

`BreakableShapedRecipe` is a shaped crafting recipe that applies damage to damageable crafting-remaining items instead of returning them undamaged.

The standard vanilla behavior returns the crafting-remaining item of each ingredient fresh and undamaged (e.g., a bucket returns an empty bucket). `BreakableShapedRecipe` instead returns the remaining item with damage carried over from the input ingredient plus an additional configurable damage amount. If the item would break, the slot is left empty.

### JSON format

```json
{
  "type": "lepidoptera_api:crafting_shaped_breakable",
  "damage": 1,
  "group": "optional_group",
  "category": "misc",
  "pattern": [
    "AB ",
    "B  "
  ],
  "key": {
    "A": { "item": "minecraft:flint_and_steel" },
    "B": { "item": "minecraft:iron_ingot" }
  },
  "result": {
    "id": "minecraft:fire_charge",
    "count": 1
  }
}
```

`"damage"` is optional and defaults to `1`.

`"category"` and `"group"` are optional and follow the same semantics as vanilla shaped recipes.

### Damage logic

For each ingredient slot:

1. If the ingredient's item has no `craftingRemainingItem`, nothing is returned (same as vanilla).
2. If the remaining item **cannot be depleted** (e.g., a bucket), it is returned undamaged (same as vanilla).
3. If the remaining item **can be depleted**:
   - A new stack is created with damage copied from the input ingredient.
   - `damage` additional damage is applied.
   - If the item breaks, the slot is left **empty** (item consumed by the craft).
   - Otherwise, the damaged item is returned.

### Java usage

`BreakableShapedRecipe` extends `ShapedRecipe` and can be used anywhere a `ShapedRecipe` is expected. The serializer is available as a static constant:

```java
BreakableShapedRecipe.SERIALIZER
```

It is registered automatically by Lepidoptera during initialization under the ID `lepidoptera_api:crafting_shaped_breakable`.

## BreakableShapelessRecipe

`BreakableShapelessRecipe` is a shapeless crafting recipe that applies damage to damageable crafting-remaining items instead of returning them undamaged. It is the shapeless equivalent of [[Breakable Shaped Recipe|Items#Breakable-Shaped-Recipe]].

### JSON format

```json
{
  "type": "lepidoptera_api:crafting_shapeless_breakable",
  "damage": 1,
  "group": "optional_group",
  "category": "misc",
  "ingredients": [
    { "item": "minecraft:flint_and_steel" },
    { "item": "minecraft:gunpowder" }
  ],
  "result": {
    "id": "minecraft:fire_charge",
    "count": 1
  }
}
```

`"damage"` is optional and defaults to `1`.

`"category"` and `"group"` are optional and follow the same semantics as vanilla shapeless recipes.

### Damage logic

Identical to [[Breakable Shaped Recipe|Items#Breakable-Shaped-Recipe]]:

1. If the ingredient's item has no `craftingRemainingItem`, nothing is returned (same as vanilla).
2. If the remaining item **cannot be depleted** (e.g., a bucket), it is returned undamaged (same as vanilla).
3. If the remaining item **can be depleted**:
   - A new stack is created with damage copied from the input ingredient.
   - `damage` additional damage is applied.
   - If the item breaks, the slot is left **empty** (item consumed by the craft).
   - Otherwise, the damaged item is returned.

### Java usage

```java
BreakableShapelessRecipe.SERIALIZER
```

Registered automatically by Lepidoptera under the ID `lepidoptera_api:crafting_shapeless_breakable`.

## Furnace Fuel

When a furnace consumes a fuel item and places its crafting-remaining item into the fuel slot, Lepidoptera applies 1 point of damage to the remaining item if it is damageable. If that damage would destroy the item, the fuel slot is left empty instead.

This behavior is automatic - no recipe or configuration is required. It applies to all furnace variants (`Furnace`, `Blast Furnace`, `Smoker`) and to any fuel item whose `craftingRemainingItem` is a damageable item.

### Implementation

`AbstractFurnaceBlockEntityMixin` intercepts the two `NonNullList.set` calls in `AbstractFurnaceBlockEntity.serverTick` that place the remaining item into the fuel slot (slot index 1). If the item being set `canBeDepleted()`, 1 damage is applied via `ItemStack.hurt`. If the item breaks, `ItemStack.EMPTY` is placed instead.

### Relationship to breakable recipes

This feature is independent of [[Breakable Shaped Recipe|Items$Breakable-Shaped-Recipe]] and [[Breakable Shapeless Recipe|Items#Breakable-Shapeless-Recipe]]. Those recipes apply configurable damage to crafting-remaining items in the crafting grid; this mixin applies a fixed 1 damage to fuel remaining items in the furnace.

---

# Leather Color API

`DyeableLeatherColor` is a client-side `ItemColor` provider for items that use Minecraft's dyed-leather color system (`DyedItemColor` data component).

## Behavior

```java
public int getColor(ItemStack itemStack, int layer) {
    return DyedItemColor.getOrDefault(itemStack, layer > 0 ? 0xFFFFFFFF : 0xA06540);
}
```

- **Layer 0** - returns the `DyedItemColor` value from the stack, or `DyeableLeatherColor.LEATHER_COLOR` (`0xA06540`, the vanilla undyed leather brown) if absent.
- **Layer 1+** - returns `0xFFFFFFFF` (opaque white), acting as a pass-through for overlay textures.

`DyeableLeatherColor.LEATHER_COLOR` is a public constant you can reference directly when setting default dye colors or performing color comparisons.

## Registration

Register the color provider in your client init:

```java
// Fabric / Quilt
ItemColors.registerItemColorHandler(new DyeableLeatherColor(), MyItems.MY_DYEABLE_ITEM);

// NeoForge (RegisterColorHandlersEvent.Item)
event.register(new DyeableLeatherColor(), MyItems.MY_DYEABLE_ITEM);
```

## Requirements

Your item must support the `DyedItemColor` data component. The easiest way is to include `DataComponents.DYED_COLOR` in the item's default component map:

```java
new Item(new Item.Properties()
    .component(DataComponents.DYED_COLOR, new DyedItemColor(DyeableLeatherColor.LEATHER_COLOR, false)));
```

---

# Equipment API

The Equipment API provides a registry for mapping items and item tags to `EquipmentSlot` values, and an `Equipment` interface for items that declare their own preferred slot. Together they enable generic slot-aware logic without hardcoding item type checks.

## `EquipmentRegistry`

A static registry mapping items and tags to equipment slots.

### Registering items

Register individual items or tags during mod initialization:

```java
// By item
EquipmentRegistry.registerEquipment(EquipmentSlot.CHEST, Items.IRON_CHESTPLATE);

// By ItemLike (any block or item that implements ItemLike)
EquipmentRegistry.registerEquipment(EquipmentSlot.FEET, MyBlocks.IRON_BOOTS_BLOCK);

// By tag
EquipmentRegistry.registerEquipment(EquipmentSlot.HEAD, MyTags.Items.HELMETS);
```

Each item or tag can only be registered once. Subsequent calls for the same key are silently ignored.

### Shift-click equip

Pass `true` as the third argument to allow the item to shift-click directly into its registered slot from the hotbar or inventory. Defaults to `false`.

```java
// Shift-clicking this item auto-equips it to HEAD without opening the inventory screen.
EquipmentRegistry.registerEquipment(EquipmentSlot.HEAD, MyItems.SPECIAL_HELMET, true);

// Tag-based registration also supports the flag.
EquipmentRegistry.registerEquipment(EquipmentSlot.HEAD, MyTags.Items.SHIFT_EQUIP_HELMETS, true);
```

> **Note:** enabling shift-click equip on a block item (registered as a `BlockItem`) will suppress block placement when shift is held, since the equip action takes precedence.

### Unregistering

```java
EquipmentRegistry.unregister(MyItems.SPECIAL_HELMET);         // direct item
EquipmentRegistry.unregister(MyTags.Items.SHIFT_EQUIP_HELMETS); // tag
```

Unregistering a direct item takes effect immediately. Unregistering a tag also clears the flattened tag cache; items from remaining tags re-appear at the next server data load or `/reload`. The nine `ApiItemTags` equipment tags cannot be unregistered.

### Querying the registry

```java
@Nullable EquipmentSlot slot = EquipmentRegistry.getSlot(itemStack);
if (slot != null) {
    entity.setItemSlot(slot, itemStack);
}
```

`getSlot` checks the direct item registry first (O(1)), then the flattened tag cache (O(1)). Tag registrations are only visible after the first server data load. Returns `null` if the item is not registered.

### Datapack tags

Items can be registered without any Java code by adding them to Lepidoptera's equipment tags in a datapack:

| Tag constant | Datapack path | Slot | Shift-click |
|---|---|---|---|
| `FEET_EQUIPMENT` | `lepidoptera_api:equipment/feet` | `FEET` | No |
| `LEGS_EQUIPMENT` | `lepidoptera_api:equipment/legs` | `LEGS` | No |
| `CHEST_EQUIPMENT` | `lepidoptera_api:equipment/chest` | `CHEST` | No |
| `HEAD_EQUIPMENT` | `lepidoptera_api:equipment/head` | `HEAD` | No |
| `BODY_EQUIPMENT` | `lepidoptera_api:equipment/body` | `BODY` | No |
| `FEET_EQUIPMENT_SHIFTABLE` | `lepidoptera_api:equipment/feet/quick_equip` | `FEET` | Yes |
| `LEGS_EQUIPMENT_SHIFTABLE` | `lepidoptera_api:equipment/legs/quick_equip` | `LEGS` | Yes |
| `CHEST_EQUIPMENT_SHIFTABLE` | `lepidoptera_api:equipment/chest/quick_equip` | `CHEST` | Yes |
| `HEAD_EQUIPMENT_SHIFTABLE` | `lepidoptera_api:equipment/head/quick_equip` | `HEAD` | Yes |

The `BODY` slot (used by wolf armor and horse armor) has no shift-click variant.

Tags are resolved to concrete items at server data load; registrations take effect without a restart via `/reload`.

## Platform routing

`EquipmentRegistry.getSlot()` is wired into vanilla's `LivingEntity.getEquipmentSlotForItem` via a Lepidoptera mixin, injected at the method's return point. If vanilla returns `MAINHAND` (meaning it found no specific slot for the item), the mixin checks the registry and overrides the result. Items registered with `EquipmentRegistry` will auto-equip when right-clicked in the inventory, matching the behavior of vanilla armor items.

---

# ItemUtils

Static utility methods for item stack manipulation.

## `copyEnchantments`

Copies all enchantments from one stack onto another. No-op if the source has no enchantments.

```java
ItemUtils.copyEnchantments(sourceStack, targetStack);
```

Uses the `DataComponents.ENCHANTMENTS` data component (1.21.1+). Does not merge - existing enchantments on `target` are replaced if `source` has any.

---

# Repairable API

The `Repairable` interface lets items opt out of anvil repair without overriding vanilla recipe logic.

## Interface

```java
package dev.satyrn.lepidoptera.api.world.item;

public interface Repairable {
    default boolean preventRepair() {
        return false;
    }
}
```

`preventRepair()` returns `false` by default - items that implement the interface but do not override the method remain repairable.

## Usage

Implement `Repairable` on any `Item` subclass:

```java
public class MySpecialSword extends SwordItem implements Repairable {

    @Override
    public boolean preventRepair() {
        return true;
    }
}
```

## How it works

Lepidoptera's `RepairItemRecipeMixin` intercepts `RepairItemRecipe.isRepairItem`. When either the item being repaired or the repair material implements `Repairable` and `preventRepair()` returns `true`, the mixin returns `false` - preventing the anvil from accepting the combination.

This is a client-visible check: the anvil UI will show the item as non-repairable, not just silently refuse to produce output.
