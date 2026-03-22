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
