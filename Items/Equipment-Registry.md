# Equipment Registry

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

### Querying the registry

```java
@Nullable EquipmentSlot slot = EquipmentRegistry.getSlot(itemStack);
if (slot != null) {
    entity.setItemSlot(slot, itemStack);
}
```

`getSlot` checks the item registry first, then falls back to a parallel tag search. Returns `null` if neither the item nor any of its tags are registered.

## `Equipment` interface

Items that know their own preferred slot can implement `Equipment` directly. Override `getPreferredSlot()` to declare it:

```java
public class MyHelmet extends Item implements Equipment {

    @Override
    public EquipmentSlot getPreferredSlot() {
        return EquipmentSlot.HEAD;
    }
}
```

The default implementation returns `EquipmentSlot.HEAD`.

`Equipment` is a plain interface - it does not automatically register the item with `EquipmentRegistry`. If you want `getSlot` to find the item, call `registerEquipment` as well, or cast to `Equipment` directly where you need the slot.

## Platform routing

`EquipmentRegistry.getSlot()` is wired into each platform's item equipment-slot hook via Lepidoptera's per-platform mixins:

- **Fabric / Quilt** - `FabricItem.getEquipmentSlot(ItemStack)` (added by Fabric API / QFAPI)
- **NeoForge** - `IItemExtension.getEquipmentSlot(ItemStack)`

The mixin runs before any other handler; if the registry has a slot registered for the item or any of its tags, that slot is returned and no further processing occurs. Items registered with `EquipmentRegistry` will auto-equip when right-clicked in the inventory, matching the behavior of vanilla armor items.

## See also

- [[Items/Repairable]] - opt items out of anvil repair
