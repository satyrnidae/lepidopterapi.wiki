# Compatibility API

The compatibility API provides a standardized pattern for downstream mods to safely integrate with optional third-party mods  without crashing if those mods are absent  and to control which registration wins when two mods register conflicting entries in the same Lepidoptera registry.

---

## `CompatibilityProvider`

Subclass `CompatibilityProvider` to encapsulate your integration with a specific optional mod. The class must have a public no-argument constructor.

```java
public class JeiCompatProvider extends CompatibilityProvider {
    @Override
    public String getModId() {
        return "jei";  // the mod ID of the optional dependency
    }

    @Override
    public void onPostInit() {
        // register JEI recipe categories, ingredient types, etc.
    }
}
```

| Method | Phase | Description |
|--------|-------|-------------|
| `getModId()` |  | Returns the mod ID this provider integrates with. **Required.** |
| `isModLoaded()` |  | Returns `true` if the target mod is loaded. Delegates to `Platform.isModLoaded(getModId())`. |
| `onPreInit()` | Pre-init | Called before items/recipes are registered. Override for early setup. |
| `onInit()` | Init | Called during main content registration. Override to register cross-mod content. |
| `onPostInit()` | Post-init | Called after all mods have initialized. Override for finalizing integrations. |
| `getPriority()` |  | Returns this provider's priority (default `Priority.LOWEST`). Override to control execution order when multiple providers target the same mod. |

---

## `Compatibility` Registry

Register providers in your mod's `preInit()` and delegate your lifecycle phases to `Compatibility`:

```java
@Override
public void preInit() {
    // Pass the class name as a string  this defers class loading so that a
    // ClassNotFoundException (when JEI is absent) never crashes your mod.
    Compatibility.register("com.example.mymod.compat.JeiCompatProvider");
    Compatibility.register("com.example.mymod.compat.CuriosCompatProvider");

    Compatibility.preInit();
}

@Override
public void init()     { Compatibility.init(); }

@Override
public void postInit() { Compatibility.postInit(); }
```

`Compatibility.register(String className)` handles all failure modes silently:

| Failure | Outcome |
|---------|---------|
| Class not found (target mod absent) | WARN log, no exception |
| Class does not extend `CompatibilityProvider` | WARN log, no exception |
| No-arg constructor missing or inaccessible | WARN log, no exception |
| Target mod not loaded at runtime | DEBUG log, provider discarded |

Providers are invoked in **descending priority order** (highest first). Use `getProviders()` to inspect the registered list.

---

## `Provider.Priority`

Priority constants for providers and registry registrations. All values are `short`.

| Constant | Value | Description |
|----------|-------|-------------|
| `HIGHEST` | `Short.MAX_VALUE` (32767) | Maximum possible  use only for critical overrides |
| `HIGH` | 100 | Elevated  use when your registration should usually win |
| `NORMAL` | 0 | Default  used by all no-priority registration overloads |
| `LOW` | -100 | Reduced  use for registrations that should defer to others |
| `LOWEST` | `Short.MIN_VALUE` (-32768) | Minimum possible  default for `Provider.getPriority()` |

> **Note:** `updateEquipment()` in `EquipmentRegistry` stores an internal priority of `Short.MAX_VALUE`, which is one above `HIGHEST`. No subsequent `registerEquipment` call (at any priority) can displace a force-updated entry.

---

## Registry Priority

Both `EquipmentRegistry` and `HungryEntityRegistry` expose priority-bearing overloads. The default (no-priority) overloads use `Provider.Priority.NORMAL`.

### `EquipmentRegistry`

```java
// No-priority (NORMAL)  existing call sites are unchanged
EquipmentRegistry.registerEquipment(EquipmentSlot.HEAD, MyItems.HELMET);

// With explicit priority  wins over a NORMAL registration for the same item
EquipmentRegistry.registerEquipment(EquipmentSlot.HEAD, MyItems.HELMET, Provider.Priority.HIGH);

// Tag-based, with priority and shift-click support
EquipmentRegistry.registerEquipment(EquipmentSlot.CHEST, MyTags.CHESTPLATES, true, Provider.Priority.LOW);
```

Conflict rule: if an item or tag is already registered at **equal or higher** priority, the new call is a no-op. A **higher**-priority registration always wins, regardless of call order.

### `HungryEntityRegistry`

```java
// No-priority (NORMAL)
HungryEntityRegistry.register(EntityType.WOLF);

// High priority  wins over a NORMAL registration for the same entity type
HungryEntityRegistry.register(EntityType.CAT, Provider.Priority.HIGH);

// Tag-based at low priority
HungryEntityRegistry.register(MyModTags.HUNGRY_ANIMALS, Provider.Priority.LOW);
```

Since `HungryEntityRegistry` is **additive** (any registered entity participates in hunger), priority primarily prevents lower-priority re-registrations from overwriting metadata recorded by higher-priority ones. The O(1) `isRegistered()` lookup is unaffected.

---

## `ModIntegration`

`ModIntegration` provides lightweight static utilities for one-off optional mod checks that do not need a full `CompatibilityProvider` class.

```java
// Check if a mod is loaded
if (ModIntegration.isModLoaded("create")) {
    // ...
}

// Conditional execution
ModIntegration.ifModLoaded("create", () -> {
    CreateIntegration.registerWheelRecipes();
});

// Safe value retrieval (returns null if mod absent)
@Nullable SomeValue val = ModIntegration.fromModOrDefault("create",
        () -> CreateApi.getSomeValue(), null);

// Safe class loading  empty if class not found or wrong type
Optional<Class<? extends MyInterface>> cls =
        ModIntegration.loadClass("com.example.SomeImpl", MyInterface.class);

// Safe instantiation  empty (with WARN log) on any failure
Optional<MyInterface> instance =
        ModIntegration.instantiate("com.example.SomeImpl", MyInterface.class);
```

| Method | Returns | Notes |
|--------|---------|-------|
| `isModLoaded(modId)` | `boolean` | Delegates to `Platform.isModLoaded` |
| `ifModLoaded(modId, action)` | `void` | Runs action only if mod is loaded |
| `fromModOrDefault(modId, supplier, fallback)` | `@Nullable T` | Calls supplier if loaded, else returns fallback |
| `loadClass(className, superType)` | `Optional<Class<? extends T>>` | Empty if class not found or doesn't extend superType |
| `instantiate(className, superType)` | `Optional<T>` | Empty on any failure; logs WARN on instantiation errors |

Both `loadClass` and `instantiate` use `ModIntegration.class.getClassLoader()` to resolve class names  this is the mod class loader that can see classes from all loaded mods.
