# Repairable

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
