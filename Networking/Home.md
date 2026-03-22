# Networking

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
