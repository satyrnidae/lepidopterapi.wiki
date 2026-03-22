# Breakable Shapeless Recipe

`BreakableShapelessRecipe` is a shapeless crafting recipe that applies damage to damageable crafting-remaining items instead of returning them undamaged. It is the shapeless equivalent of [[Items/Breakable-Shaped-Recipe]].

## JSON format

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

## Damage logic

Identical to [[Items/Breakable-Shaped-Recipe#damage-logic|Breakable Shaped Recipe]]:

1. If the ingredient's item has no `craftingRemainingItem`, nothing is returned (same as vanilla).
2. If the remaining item **cannot be depleted** (e.g., a bucket), it is returned undamaged (same as vanilla).
3. If the remaining item **can be depleted**:
   - A new stack is created with damage copied from the input ingredient.
   - `damage` additional damage is applied.
   - If the item breaks, the slot is left **empty** (item consumed by the craft).
   - Otherwise, the damaged item is returned.

## Java usage

```java
BreakableShapelessRecipe.SERIALIZER
```

Registered automatically by Lepidoptera under the ID `lepidoptera_api:crafting_shapeless_breakable`.

## See also

- [[Items/Breakable-Shaped-Recipe]] - shaped variant
- [[Items/Furnace-Fuel-Damage]] - damage applied to damageable fuel remaining items in furnaces
