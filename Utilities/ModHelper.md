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
