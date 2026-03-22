# Configuration Extensions

Lepidoptera extends Cloth Config's `YamlConfigSerializer` with comment injection and a nesting interface for multi-section configs.

## `CommentedYamlConfigSerializer<T>`

A drop-in replacement for `YamlConfigSerializer` that writes `@YamlComment` annotations as YAML comments on serialization.

### Setup

Pass it to Cloth Config's `AutoConfig.register`:

```java
AutoConfig.register(MyConfig.class,
    (definition, configClass) ->
        new CommentedYamlConfigSerializer<>(definition, configClass));
```

With a custom comment line length (default is `120`):

```java
new CommentedYamlConfigSerializer<>(definition, configClass, 80)
```

`MIN_LINE_LENGTH` is enforced automatically; values below the minimum are clamped.

### Custom output path

By default the serializer writes to `config/<name>.yaml` where `<name>` comes from the `@Config` annotation. To write to a subdirectory, pass a relative path as the fourth constructor argument:

```java
AutoConfig.register(MyConfig.class,
    (definition, configClass) ->
        new CommentedYamlConfigSerializer<>(definition, configClass,
            CommentedYamlConfigSerializer.DEFAULT_LINE_LENGTH,
            "mymod/config.yaml"));
```

The path is resolved relative to the platform's config directory (`Platform.getConfigFolder()`). Intermediate directories are created automatically.

### Deserialization

On load, the serializer strips YAML directive lines (lines starting with `!!`) before parsing. This prevents class-instantiation directives in config files from causing errors.

---

## `@YamlComment`

Annotate config fields, getter methods, or types to generate comments in the output YAML file.

The annotation is resolved from **public instance fields first**, then from getter methods if no field is found. Config classes using public fields (rather than getter/setter pairs) are fully supported.

### Attributes

| Attribute | Type | Default | Description |
|---|---|---|---|
| `value` | `String` | `""` | The main comment text. |
| `sectionHeader` | `boolean` | `false` | Emits the comment as a section header (blank line before it). |
| `note` | `String` | `""` | Appended as a "Note: ..." line. Leader overridable via `noteLeader`. |
| `defaultValue` | `String` | `""` | Appended as a "Default value: ..." line. Leader overridable via `defaultValueLeader`. |
| `emitType` | `boolean` | `true` | Appends the Java type name to the comment. |
| `emitChildren` | `boolean` | `true` | Recurses into nested config objects when building the comment map. |

### Example

```java
@Config(name = "hungry_wolves")
public class HungryWolvesConfig implements ConfigData {

    @YamlComment(value = "Enable the starvation system.",
                 defaultValue = "false")
    public boolean doStarvation = false;

    @YamlComment(value = "Damage dealt per starvation tick.",
                 note = "Accepts decimal values.",
                 defaultValue = "1.0")
    public float starvationDamage = 1.0f;
}
```

Produces YAML output roughly like:

```yaml
# Enable the starvation system. (boolean)
# Default value: false
doStarvation: false

# Damage dealt per starvation tick. (float)
# Note: Accepts decimal values.
# Default value: 1.0
starvationDamage: 1.0
```

---

## `NestingConfigData<T>`

An extension of Cloth Config's `ConfigData` for config classes that can copy their state from another instance. Used for multi-section configs that need to merge network-pushed values with local defaults.

```java
public interface NestingConfigData<T extends NestingConfigData<T>> extends ConfigData {
    void copyFrom(T other);
}
```

Implement `copyFrom` to do a field-by-field copy from the source instance to `this`. Lepidoptera itself uses this pattern with `ServerConfigSync` overlays - the server-pushed config is decoded into a separate instance and then optionally merged into the local config via `copyFrom`.

---

## Network Config Sync (Server to Client)

*See [[Networking/Config-Sync|Config-Sync]].*
