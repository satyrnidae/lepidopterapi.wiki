# Default Leather Color Implementation

## `DyeableLeatherColor`

`DyeableLeatherColor` is a client-side `ItemColor` provider for items that use Minecraft's dyed-leather color system (`DyedItemColor` data component).

### Behavior

```java
public int getColor(ItemStack itemStack, int layer) {
    return DyedItemColor.getOrDefault(itemStack, layer > 0 ? 0xFFFFFFFF : 0xA06540);
}
```

- **Layer 0** - returns the `DyedItemColor` value from the stack, or `DyeableLeatherColor.LEATHER_COLOR` (`0xA06540`, the vanilla undyed leather brown) if absent.
- **Layer 1+** - returns `0xFFFFFFFF` (opaque white), acting as a pass-through for overlay textures.

`DyeableLeatherColor.LEATHER_COLOR` is a public constant you can reference directly when setting default dye colors or performing color comparisons.

### Registration

Register the color provider in your client init:

```java
// Fabric / Quilt
ItemColors.registerItemColorHandler(new DyeableLeatherColor(), MyItems.MY_DYEABLE_ITEM);

// NeoForge (RegisterColorHandlersEvent.Item)
event.register(new DyeableLeatherColor(), MyItems.MY_DYEABLE_ITEM);
```

### Requirements

Your item must support the `DyedItemColor` data component. The easiest way is to include `DataComponents.DYED_COLOR` in the item's default component map:

```java
new Item(new Item.Properties()
    .component(DataComponents.DYED_COLOR, new DyedItemColor(DyeableLeatherColor.LEATHER_COLOR, false)));
```
