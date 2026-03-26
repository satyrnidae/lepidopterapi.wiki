Welcome to the Lepidoptera API wiki!

---

Lepidoptera is a shared Minecraft mod library targeting **Fabric**, **NeoForge**, and **Quilt** via [Architectury](https://docs.architectury.dev/). It provides reusable systems for:

- **Networking:** cross-platform play-phase packet channels and server-to-client config sync
- **Equipment:** registry for mapping items and tags to equipment slots, with per-platform auto-equip hooks
- **Crafting:** shaped recipes that damage remaining items on craft; furnace fuel damage support
- **Entity food:** hunger, saturation, and starvation system for non-player entities, activated per entity type via `HungryEntityRegistry` or the `lepidoptera_api:ticks_food` datapack tag
- **Config:** commented YAML serializer and overlay system for network-pushed config values (requires [Cloth Config](https://modrinth.com/mod/cloth-config))
- **Utilities:** mod metadata helpers, item stack utilities, annotation support, and translation key builders
- **Compatibility:** optional third-party mod integration helpers and priority-based registry conflict resolution
- **Test content:** the [[Alchemical Alembic|Items#Alchemical-Alembic]] item for verifying breakable crafting, furnace fuel damage, and equipment registry in-game

## Dependency setup

Add the dev.satyrn maven repository:

```gradle
repositories {
    maven {
        name = "Satyrn's Orbit"
        url = "https://maven.satyrn.dev"
    }
}
```

Add Lepidoptera to your mod's dependencies:

```gradle
dependencies {
    modApi "dev.satyrn.lepidoptera:lepidopterapi-<platform>:<version>"
}
```

Depending on your build setup, you may need to exclude certain groups from the dependency:
```gradle
dependencies {
    modApi("dev.satyrn.lepidoptera:lepidopterapi-<platform>:<version>") {
        exclude(group: "net.fabricmc.fabric-api")
        exclude(group: "net.fabricmc")
        exclude(group: "org.quiltmc.quilted-fabric-api")
        exclude(group: "org.quiltmc")
        exclude(group: "dev.architectury")
    }
}
```

Replace `<platform>` with `common`, `fabric`, `neoforge`, or `quilt`.

The `common` platform should only be used in the case of Architectury projects with a `common` sub-project. It is automatically shadowed in each of the other platform distributions.
