# Folia Compatibility

This page explains how RegionWeave achieves thread safety on Folia and why that matters for server operators.

---

## What is Folia?

[Folia](https://github.com/PaperMC/Folia) is a Paper fork that divides the world into independent regions and ticks each one on a separate thread. This allows a server with 200+ players to exploit multiple CPU cores, dramatically improving performance on large survival servers.

The trade-off is strict: **each piece of world state is owned by exactly one thread at a time.** Accessing a block or entity from the wrong thread produces undefined behaviour — typically a crash or silent data corruption.

---

## The problem with legacy plugins

Legacy plugins call `Bukkit.getScheduler().runTask(...)` for everything. On Paper that is fine: there is one thread, so there is no "wrong" thread. On Folia, `runTask` dispatches to the **global region** — a thread that does not own any specific chunk. Touching a block from there is illegal.

```java
// BROKEN on Folia — touching a block from the global region thread
Bukkit.getScheduler().runTask(plugin, () -> {
    Block block = world.getBlockAt(x, y, z); // wrong thread!
});
```

---

## How RegionWeave solves it

### 1. Environment detection

At startup, RegionWeave probes for Folia's `RegionizedServer` class:

```java
// ServerEnvironment.java
try {
    Class.forName("io.papermc.paper.threadedregions.RegionizedServer", false, cl);
    return ServerType.FOLIA;
} catch (ClassNotFoundException ignored) { ... }
```

The result is cached and used to select the correct scheduler adapter.

### 2. SchedulerAdapter

All scheduling goes through a single interface. The concrete implementation is selected at startup and injected everywhere:

```
ServerType.FOLIA   → FoliaSchedulerAdapter
ServerType.PAPER   → PaperSchedulerAdapter
ServerType.SPIGOT  → SpigotSchedulerAdapter
```

The interface exposes location-aware and entity-aware scheduling:

```java
void runAtLocation(Location location, Runnable task);
void runAtEntity(Entity entity, Runnable task);
```

On **Folia**, these call the correct Folia API:
```java
// FoliaSchedulerAdapter.java
Bukkit.getRegionScheduler().execute(plugin, location, task);
entity.getScheduler().run(plugin, t -> task.run(), null);
```

On **Paper/Spigot**, they simply delegate to `runSync` — there is only one thread so no special handling is needed.

### 3. Event handlers

Bukkit events fire on the thread that owns the relevant location:
- **Paper/Spigot:** always the main thread
- **Folia:** the region thread that owns the event's location

This means event handlers in RegionWeave can always safely read block and entity data directly — no extra scheduling needed:

```java
@EventHandler
public void onBlockBreak(BlockBreakEvent event) {
    // Safe on both Paper and Folia: we are already on the correct thread
    Claim claim = claimManager.findAt(event.getBlock().getLocation());
    ...
}
```

### 4. Async I/O

Database reads and writes always go through `runAsync`. Primitive data is captured before the async call; Bukkit objects (Block, Entity, Location) are never passed to an async thread:

```java
// CORRECT — capture primitives before going async
final UUID ownerId = player.getUniqueId();     // primitive (UUID)
final String world = loc.getWorld().getName(); // primitive (String)
final int minX = loc.getBlockX() >> 4 << 4;   // primitive (int)

plugin.scheduler().runAsync(() -> {
    storage.saveClaim(ownerId, world, minX, ...); // safe: no Bukkit objects
});
```

### 5. TOCTOU race prevention

On Folia, two players in different regions could simultaneously submit a `/claim` command for adjacent chunks. Without synchronisation, both would pass the overlap check before either one is added to the index — creating overlapping claims.

`ClaimManager.createClaim` uses a `synchronized` block that covers both the overlap check and the index insertion:

```java
synchronized (this) {
    if (index.findAt(minX, minZ, worldName) != null) {
        onFailure.accept("claim-overlap");
        return;
    }
    // check + add is atomic — no other thread can slip in between
    final Claim claim = new Claim(...);
    index.add(claim);
    byId.put(claim.getId(), claim);
}
// async save happens outside the lock — index is already consistent
```

---

## Threading rules enforced throughout the codebase

| Rule | Enforced by |
|------|-------------|
| Never access World/Block/Entity from async | Code review + documented contract in SchedulerAdapter Javadoc |
| Location-specific work uses `runAtLocation` | FoliaSchedulerAdapter |
| Entity mutations use `runAtEntity` | FoliaSchedulerAdapter |
| All I/O uses `runAsync` | ClaimManager |
| Overlap check + index update is atomic | `synchronized (ClaimManager.this)` |
| Storage methods serialized against concurrent async calls | `synchronized` on SqliteBackend methods |

---

## Verifying Folia mode

When RegionWeave loads on a Folia server, the console shows:

```
[RegionWeave] RegionWeave enabled in FOLIA mode.
```

You can also check at runtime by inspecting `ServerEnvironment.isFolia()` from the API.
