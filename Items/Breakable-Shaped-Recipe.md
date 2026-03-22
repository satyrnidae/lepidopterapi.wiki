# Breakable Shaped Recipe

`BreakableShapedRecipe` is a shaped crafting recipe that applies damage to damageable crafting-remaining items instead of returning them undamaged.

The standard vanilla behavior returns the crafting-remaining item of each ingredient fresh and undamaged (e.g., a bucket returns an empty bucket). `BreakableShapedRecipe` instead returns the remaining item with damage carried over from the input ingredient plus an additional configurable damage amount. If the item would break, the slot is left empty.

## JSON format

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

## Damage logic

For each ingredient slot:

1. If the ingredient's item has no `craftingRemainingItem`, nothing is returned (same as vanilla).
2. If the remaining item **cannot be depleted** (e.g., a bucket), it is returned undamaged (same as vanilla).
3. If the remaining item **can be depleted**:
   - A new stack is created with damage copied from the input ingredient.
   - `damage` additional damage is applied.
   - If the item breaks, the slot is left **empty** (item consumed by the craft).
   - Otherwise, the damaged item is returned.

## Java usage

`BreakableShapedRecipe` extends `ShapedRecipe` and can be used anywhere a `ShapedRecipe` is expected. The serializer is available as a static constant:

```java
BreakableShapedRecipe.SERIALIZER
```

It is registered automatically by Lepidoptera during initialization under the ID `lepidoptera_api:crafting_shaped_breakable`.

## See also

- [[Items/Breakable-Shapeless-Recipe]] - shapeless variant with the same damage mechanics
- [[Items/Furnace-Fuel-Damage]] - damage applied to damageable fuel remaining items in furnaces
