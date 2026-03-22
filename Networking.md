# Packet Registry

`PacketChannels` is the static entry point for Lepidoptera's cross-platform play-phase packet API. A single shared call site works identically on Fabric, NeoForge, and Quilt - no platform-specific wiring is needed in consuming mods.

## Registering channels

Channels must be registered on **both sides** during mod initialization, before any player connects.

```java
// C2S channel (client → server)
PacketChannels.registerServerChannel(new ResourceLocation(MOD_ID, "my_action"));

// S2C channel (server → client)
PacketChannels.registerClientChannel(new ResourceLocation(MOD_ID, "my_update"));
```

## Receiving packets

**Server side** (C2S):

```java
PacketChannels.registerServerReceiver(
    new ResourceLocation(MOD_ID, "my_action"),
    (ctx, buf) -> {
        int value = buf.readVarInt();
        ctx.server().execute(() -> handleAction(ctx.player(), value));
    }
);
```

**Client side** (S2C):

```java
PacketChannels.registerClientReceiver(
    new ResourceLocation(MOD_ID, "my_update"),
    (ctx, buf) -> {
        String data = buf.readUtf();
        ctx.client().execute(() -> applyUpdate(data));
    }
);
```

> **Threading:** Receivers run on the **Netty IO thread**. Read the buffer immediately, then dispatch any game-state mutations via `ctx.server().execute()` or `ctx.client().execute()`.

## Sending packets

**From a receiver** - the context implements `PacketSender` directly:

```java
FriendlyByteBuf reply = new FriendlyByteBuf(Unpooled.buffer());
reply.writeUtf("pong");
ctx.send(new ResourceLocation(MOD_ID, "my_update"), reply);
```

**To a specific player outside a receiver** (e.g. on config reload):

```java
FriendlyByteBuf buf = new FriendlyByteBuf(Unpooled.buffer());
buf.writeVarInt(42);
PacketChannels.sendToPlayer(player, new ResourceLocation(MOD_ID, "my_update"), buf);
```

Check channel availability before sending if the remote end may not have the channel registered:

```java
if (ctx.canSend(new ResourceLocation(MOD_ID, "my_update"))) {
    ctx.send(...);
}
```

## Connection lifecycle callbacks

### Server ready

Fires when a Lepidoptera-aware client joins. This is the first safe point to send S2C packets to that player.

```java
PacketChannels.registerServerReadyCallback(ctx -> {
    sendInitialState(ctx);
});
```

### Client ready

Fires when the client joins a Lepidoptera-aware server. First safe point to send C2S packets.

```java
PacketChannels.registerClientReadyCallback(ctx -> {
    requestServerData(ctx);
});
```

### Client disconnect

Fires when the client leaves a server. Use this to clear any server-pushed state.

```java
PacketChannels.registerClientDisconnectCallback(() -> {
    MyMod.clearServerState();
});
```

Neither ready callback fires for vanilla peers - Lepidoptera checks that the remote end has at least one registered Lepidoptera channel before firing.

## Context types

Both context types extend `PacketSender` and provide access to the underlying connection objects.

| Method | `ServerPlayContext` | `ClientPlayContext` |
|---|---|---|
| `send(id, buf)` | ✔ | ✔ |
| `canSend(id)` | ✔ | ✔ |
| `server()` | `MinecraftServer` | - |
| `player()` | `ServerPlayer` | - |
| `handler()` | `ServerGamePacketListenerImpl` | `ClientPacketListener` |
| `client()` | - | `Minecraft` |

---

# Config Sync

`ServerConfigSync` builds on the [[Networking/Home|Networking]] API to provide full server-to-client config synchronization. It handles version handshaking, pushing config values on join, optional server-enforced client-side overrides, and clearing pushed values on disconnect - with no per-mod packet boilerplate.

## Concepts

**`ConfigCodec<T>`** - Pairs encode and decode for one config type. You implement one per config category.

**`ConfigOverlay<T>`** - Holds a server-pushed value that takes priority over local config. Populated on join, cleared on disconnect.

**`SyncedConfig<T>`** - Pairs a local config instance with a `ConfigOverlay<T>`. Its `get()` method returns the server-pushed value when active, falling back to the local config otherwise. The preferred way to hold a synced config reference.

**`ServerConfigSync`** - Built once at init time via a fluent builder. Registers three packet channels under `lepidoptera:<modId>/` and wires all handlers automatically.

## Step 1 - Implement `ConfigCodec<T>`

```java
public enum CommonConfigCodec implements ConfigCodec<CommonConfig> {
    INSTANCE;

    @Override
    public void encode(CommonConfig value, FriendlyByteBuf buf) {
        buf.writeBoolean(value.doAnimalStarvation());
        buf.writeFloat(value.starvationDamage());
    }

    @Override
    public CommonConfig decode(FriendlyByteBuf buf) {
        boolean doStarvation = buf.readBoolean();
        float damage = buf.readFloat();
        return new NetworkCommonConfig(doStarvation, damage);
    }
}
```

`decode` can return any type - a plain record, a network-specific value object, or the same interface type used by your on-disk config. The decoded value is stored directly in the overlay.

## Step 2 - Register during mod init and obtain `SyncedConfig<T>` handles

Call the builder from common mod initialization (runs on both sides). The `commonConfig` and `clientOverride` convenience overloads create the overlay internally and return a `SyncedConfig<T>` that you hold for later access:

```java
ServerConfigSync.Builder builder = ServerConfigSync.builder(MOD_ID)
    .networkVersion(1, MOD_ID + ".network.versionMismatch");

// Each call returns a SyncedConfig<T> - store these for call-site access.
public static final SyncedConfig<CommonConfig> COMMON_CONFIG =
    builder.commonConfig(CommonConfigCodec.INSTANCE, getLocalConfig().getCommon());

public static final SyncedConfig<ClientConfig> CLIENT_CONFIG =
    builder.clientOverride(
        () -> getServerConfig().shouldOverrideClientConfig(),
        ClientConfigCodec.INSTANCE,
        getLocalConfig().getClientOverrides());

// Finalize registration after all categories are added.
public static final ServerConfigSync CONFIG_SYNC = builder.register();
```

`register()` returns the `ServerConfigSync` instance. Hold it if you need to broadcast config changes after initialization.

## Step 3 - Read through `SyncedConfig` at call sites

```java
public static CommonConfig getCommonConfig() {
    return COMMON_CONFIG.get();
}
```

`SyncedConfig.get()` returns the server-pushed value when a sync is active and the local config otherwise. No manual overlay handling is needed.

### Low-level alternative

If you need direct access to the overlay (e.g. to inject into an existing call site that already uses `ConfigOverlay`), use the four-argument builder overloads that return `Builder` and accept an explicit `Supplier<T>` and `ConfigOverlay<T>`:

```java
public static final ConfigOverlay<CommonConfig> COMMON_OVERLAY = new ConfigOverlay<>();

ServerConfigSync.Builder builder = ServerConfigSync.builder(MOD_ID)
    .networkVersion(1, MOD_ID + ".network.versionMismatch")
    .commonConfig(
        CommonConfigCodec.INSTANCE,
        () -> getServerConfig().getCommon(),
        COMMON_OVERLAY)
    .clientOverride(
        () -> getServerConfig().shouldOverrideClientConfig(),
        ClientConfigCodec.INSTANCE,
        () -> getServerConfig().getClientOverrides(),
        CLIENT_OVERLAY);

public static final ServerConfigSync CONFIG_SYNC = builder.register();
```

```java
// Read at call sites:
public static CommonConfig getCommonConfig() {
    return COMMON_OVERLAY.get().orElseGet(() -> localConfig().getCommon());
}
```

## Builder reference

| Method | Returns | Description |
|---|---|---|
| `networkVersion(int version, String mismatchKey)` | `Builder` | Sets the protocol version. Clients with a different version are disconnected. Increment whenever the wire format changes. `mismatchKey` is an i18n key that receives `(serverVersion, clientVersion)` as format arguments. |
| `commonConfig(codec, localConfig)` | `SyncedConfig<T>` | Convenience overload. Creates the overlay internally, registers the category, and returns a `SyncedConfig<T>` for call-site access. |
| `commonConfig(codec, source, overlay)` | `Builder` | Low-level overload. Uses an explicit `Supplier<T>` source and `ConfigOverlay<T>`. Chains for fluent use. |
| `clientOverride(enabled, codec, localConfig)` | `SyncedConfig<T>` | Convenience overload. Registers an optional override sent only when `enabled` returns `true`. Creates the overlay internally. |
| `clientOverride(enabled, codec, source, overlay)` | `Builder` | Low-level overload. Uses an explicit `Supplier<T>` and `ConfigOverlay<T>`. Chains for fluent use. |
| `register()` | `ServerConfigSync` | Wires all channels and returns the `ServerConfigSync` instance. |

## `SyncedConfig<T>` reference

| Method | Description |
|--------|-------------|
| `get()` | Returns the server-pushed value if a sync is active, otherwise the local config. Thread-safe - `volatile` backing field. |
| `local()` | Returns the local config instance regardless of any active overlay. Used internally as the server-side source supplier. |
| `overlay()` | Returns the underlying `ConfigOverlay<T>`. Use when integrating with low-level API call sites. |

## Packet sequence

```
Client joins with Lepidoptera installed:
  Server → S2C version packet  (server's networkVersion)
  Server → S2C config packet

Client receives version:
  Client → C2S version echo    (client's networkVersion)
  If versions differ: server disconnects client with mismatchKey message

Client receives config:
  Overlays populated from decoded values

Client disconnects:
  All registered overlays cleared automatically
```

If a client does not have the mod installed, no version packet is received, no ready callback fires, and no sync occurs. The client's local config applies.

## Broadcasting config changes

After a server-side config reload, push updated values to connected players:

```java
// All connected players
CONFIG_SYNC.broadcastToAll(server);

// One specific player
CONFIG_SYNC.sendTo(player);
```

## Client config refresh

A client can request a re-push by sending an empty packet on the `lepidoptera:<modId>/config_req` channel. The server responds with a full config packet.

```java
ResourceLocation configReq = new ResourceLocation("lepidoptera", MOD_ID + "/config_req");
ctx.send(configReq, new FriendlyByteBuf(Unpooled.buffer()));
```

## Version mismatch message

Add the i18n key to your lang file. The two arguments are the server version and client version integers:

```json
{
  "mymod.network.versionMismatch": "Incompatible mod version. Server: %s, Client: %s"
}
```

## Threading

`ConfigOverlay.get()` is safe to call from the main game thread. `set()` and `clear()` are called from the Netty IO thread by Lepidoptera. The backing field is `volatile` - no additional synchronization is needed.
