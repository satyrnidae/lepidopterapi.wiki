# Furnace Fuel Damage

When a furnace consumes a fuel item and places its crafting-remaining item into the fuel slot, Lepidoptera applies 1 point of damage to the remaining item if it is damageable. If that damage would destroy the item, the fuel slot is left empty instead.

This behavior is automatic - no recipe or configuration is required. It applies to all furnace variants (`Furnace`, `Blast Furnace`, `Smoker`) and to any fuel item whose `craftingRemainingItem` is a damageable item.

## Implementation

`AbstractFurnaceBlockEntityMixin` intercepts the two `NonNullList.set` calls in `AbstractFurnaceBlockEntity.serverTick` that place the remaining item into the fuel slot (slot index 1). If the item being set `canBeDepleted()`, 1 damage is applied via `ItemStack.hurt`. If the item breaks, `ItemStack.EMPTY` is placed instead.

## Relationship to breakable recipes

This feature is independent of [[Items/Breakable-Shaped-Recipe]] and [[Items/Breakable-Shapeless-Recipe]]. Those recipes apply configurable damage to crafting-remaining items in the crafting grid; this mixin applies a fixed 1 damage to fuel remaining items in the furnace.
