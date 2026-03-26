# ModHelper

`ModHelper` is a static utility class for introspecting mod metadata at runtime via the `@ModMeta` annotation.

## `@ModMeta`

Annotate your mod's main class to provide metadata:

```java
@ModMeta(value = "mymod", name = "My Mod", semVer = "1.0.0+1.21.1")
public class MyMod implements LepidopteraMod { ... }
```

| Attribute | Description |
|---|---|
| `value` | Mod ID |
| `name` | Human-readable mod name (optional) |
| `semVer` | Semantic version string (parsed by `SemVer`) |

## Methods

All methods resolve against the **calling class** (via stack introspection) when called without arguments, or against an explicit `Class<?>` argument.

```java
// Resolved from calling class's @ModMeta
String id = ModHelper.modId();
String name = ModHelper.friendlyName();   // "My Mod v1.0.0"
SemVer ver = ModHelper.version();

// Explicit class
ModHelper.friendlyName(MyMod.class);

// Build a ResourceLocation namespaced to the calling mod
ResourceLocation loc = ModHelper.newResource("config/mymod.json");
```

`friendlyName()` returns `"<name> v<semver>"` if both are present, or falls back to the class name if `@ModMeta` is absent.

---

# ModIntegration

`ModIntegration` provides static utilities for safely integrating with optional third-party mods without hard dependencies. Use it for lightweight one-off checks; for full lifecycle integration see [[Compatibility]].

## Methods

| Method | Description |
|--------|-------------|
| `isModLoaded(modId)` | Returns `true` if the given mod is loaded. Delegates to `Platform.isModLoaded`. |
| `ifModLoaded(modId, action)` | Runs the `Runnable` only if the mod is loaded. |
| `fromModOrDefault(modId, supplier, fallback)` | Returns `supplier.get()` if the mod is loaded, else returns `fallback` (may be `null`). |
| `loadClass(className, superType)` | Loads a class by name; returns `Optional.empty()` if not found or wrong type. |
| `instantiate(className, superType)` | Loads and instantiates a class; returns `Optional.empty()` on any failure (logs WARN). |

## Usage

```java
// Simple presence check
if (ModIntegration.isModLoaded("jei")) {
    // ...
}

// Conditional block
ModIntegration.ifModLoaded("create", () -> {
    CreateIntegration.registerRecipes();
});

// Safe instantiation of an optional integration class
Optional<MyInterface> impl =
        ModIntegration.instantiate("com.example.compat.CreateImpl", MyInterface.class);
impl.ifPresent(MyInterface::register);
```

Both `loadClass` and `instantiate` use the mod class loader so that all loaded mod classes are resolvable by name.

---

# NotInitializable

A base guard for utility (static-only) classes and mixin classes that should never be instantiated.

Call from the private constructor to throw `AssertionError` at runtime if instantiation is attempted:

```java
public final class MyUtils {
    private MyUtils() {
        NotInitializable.staticClass(MyUtils.class);
    }
}
```

For mixin classes:

```java
@Mixin(SomeTarget.class)
public abstract class SomeTargetMixin {
    private SomeTargetMixin() {
        NotInitializable.mixinClass(SomeTargetMixin.class);
    }
}
```

Both variants throw `AssertionError` with the class name in the message.

---

# TranslationKeys

`TranslationKeys` is a utility class that generates standard translation key strings scoped to a mod's ID. Use it from your platform-specific language provider to stay consistent with Lepidoptera's key conventions and avoid typos in raw key strings.

## Location

```
dev.satyrn.lepidoptera.api.data.provider.client.lang.TranslationKeys
```

## Methods

All methods that accept `ModMeta` derive the mod ID from `ModMeta.value()`. Annotate your mod's main class with `@ModMeta` and pass its annotation instance, or pass the class directly if your lang provider already holds a reference.

### Cloth Config keys

| Method | Output key |
|--------|-----------|
| `configTitle(meta)` | `text.autoconfig.<modid>.title` |
| `configKey(meta, key)` | `text.autoconfig.<modid>.<key>` |
| `configOption(meta, key)` | `text.autoconfig.<modid>.option.<key>` |
| `configOption(meta, parent, key)` | `text.autoconfig.<modid>.option.<parent>.<key>` |

### Miscellaneous

| Method | Output key |
|--------|-----------|
| `tip(meta, key)` | `<modid>.tip.<key>` |
| `item(itemLike)` | `item.<namespace>.<path>` (delegates to `Item.getDescriptionId()`) |

## Usage example

```java
@Override
protected void addTranslations() {
    this.add(TranslationKeys.item(MyItems.WIDGET.get()), "Widget");

    this.add(TranslationKeys.configTitle(this.metadata), "My Mod");
    this.add(TranslationKeys.configOption(this.metadata, "enableWidgets"), "Enable Widgets");
    this.add(TranslationKeys.configOption(this.metadata, "widget", "color"), "Widget Color");

    this.add(TranslationKeys.tip(this.metadata, "widgetUse"), "Right-click to use.");
}
```

## See also

- NeoForge data generation: `ModLanguageProvider` in `dev.satyrn.lepidoptera.neoforge.api.provider.client.lang`

---

# VariablesAreNonnullByDefault

A JSR-305 package-level annotation that marks all local variables in the annotated package as `@Nonnull` by default.

Apply it in `package-info.java`:

```java
@VariablesAreNonnullByDefault
package dev.example.mymod;

import dev.satyrn.lepidoptera.annotations.VariablesAreNonnullByDefault;
```

This propagates non-null semantics to local variables without requiring individual `@Nonnull` annotations on each one. Static analysis tools and IDEs that understand `@TypeQualifierDefault` will treat all local variables in the package as non-null unless explicitly annotated with `@Nullable`.
