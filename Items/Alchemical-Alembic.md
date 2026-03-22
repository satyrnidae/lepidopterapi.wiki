# Alchemical Alembic
<img width="255" height="301" alt="image" src="https://github.com/user-attachments/assets/bc932801-d0ff-44f0-b6f1-e8f087fb40b8" />

The Alchemical Alembic (`lepidoptera_api:alchemical_alembic`) is a **test item** bundled with Lepidoptera API. It exists solely to provide a concrete, playable item for verifying the breakable crafting, furnace fuel damage, and equipment registry features at runtime. It is not intended as gameplay content.

## Crafting

```
[ ]  [I]  [ ]
[S]  [F]  [G]
[I]  [ ]  [I]
```

`I` = Iron Ingot, `F` = Glass Bottle, `S` = Soul Soil, `G` = Glowstone Dust

## Properties

| Property | Value |
|----------|-------|
| ID | `lepidoptera_api:alchemical_alembic` |
| Durability | 5 |
| Crafting remainder | Itself (damaged) |
| Repairable | No - blocked by `Repairable.preventRepair()` |
| Equipment slot | `HEAD` |
| Fuel burn time | 200 ticks (1 smelt) |

## Breakable crafting recipes

The alembic participates in two test recipes, each using `damage: 1`. After each craft, the alembic is returned to the crafting grid with 1 additional damage point. After 5 crafts it breaks and the slot is left empty.

### Shapeless - Alembic + Iron Ingot → Gold Ingot

Ingredients: 1 × Alchemical Alembic, 1 × Iron Ingot
Result: 1 × Gold Ingot

See [[Items/Breakable-Shapeless-Recipe]] for the recipe type.

### Shaped - Soul Sand Cross → Gunpowder

```
[ ]  [S]  [ ]
[S]  [A]  [S]
[ ]  [S]  [ ]
```

`S` = Soul Sand, `A` = Alchemical Alembic
Result: 1 × Gunpowder

See [[Items/Breakable-Shaped-Recipe]] for the recipe type.

## Furnace fuel

Placing the alembic in the furnace fuel slot burns for 200 ticks. Because the alembic is its own crafting remainder and is damageable, the [[Items/Furnace-Fuel-Damage]] mixin returns it with 1 additional damage after each use. After 5 uses the item breaks and nothing is returned.

## Creative tab

The alembic appears in the **Tools & Utilities** tab of the Creative inventory. This can be suppressed via the `showAlembicInCreativeTabs` config option.

## Equipment slot

When right-clicked, the alembic auto-equips to the `HEAD` slot via the [[Items/Equipment-Registry]]. This exercises the per-platform mixin hooks on Fabric, NeoForge, and Quilt.

Shift-clicking from the hotbar or inventory also equips it directly, controlled by the `alchemicalAlembicCanShiftClick` config option (default: `true`).

## Config options

| Option | Default | Description |
|--------|---------|-------------|
| `enableAlchemicalAlembicRecipes` | `true` | Loads the breakable alembic crafting recipes. Requires a server restart or `/reload`. Synced to clients on join. |
| `alchemicalAlembicCanShiftClick` | `true` | Allows shift-click equip to the `HEAD` slot. Requires a server restart. Synced to clients on join. |
| `showAlembicInCreativeTabs` | `true` | Shows the alembic in the Creative menu's Tools & Utilities tab. |