# Developer API

RegionWeave exposes a simple API for other plugins that want to read claim data or react to claim events.

> **Current status:** The API is available via direct class access in v0.1.0. A dedicated API artifact with a stable interface will be published to Maven in v0.2.0.

---

## Adding RegionWeave as a soft dependency

### plugin.yml

```yaml
softdepend: [RegionWeave]
```

Using `softdepend` (not `depend`) means your plugin loads even if RegionWeave is absent — handle that case gracefully.

---

## Accessing the API

```java
import dev.regionweave.RegionWeavePlugin;
import dev.regionweave.claim.Claim;
import dev.regionweave.claim.ClaimManager;

public final class MyPlugin extends JavaPlugin {

    private ClaimManager claimManager;

    @Override
    public void onEnable() {
        final Plugin rw = getServer().getPluginManager().getPlugin("RegionWeave");
        if (rw instanceof RegionWeavePlugin regionWeave) {
            claimManager = regionWeave.claimManager();
            getLogger().info("RegionWeave integration enabled.");
        } else {
            getLogger().info("RegionWeave not found — integration disabled.");
        }
    }
}
```

---

## ClaimManager API

### Look up a claim by location

```java
// Safe from any thread — lock-free O(1) index lookup
Location loc = player.getLocation();
Claim claim = claimManager.findAt(loc);

if (claim != null) {
    UUID owner = claim.getOwnerId();
    boolean trusted = claim.isTrusted(player.getUniqueId());
}
```

### Look up by block coordinates

```java
Claim claim = claimManager.findAt(blockX, blockZ, worldName);
```

### Get all claims owned by a player

```java
// O(n) — avoid calling per-tick
List<Claim> claims = claimManager.getByOwner(playerId);
```

### Get a claim by its UUID

```java
Claim claim = claimManager.getById(claimId);
```

---

## Claim API

```java
// Identity
UUID id        = claim.getId();
UUID owner     = claim.getOwnerId();
String world   = claim.getWorldName();

// Geometry
int minX = claim.getMinX();
int minZ = claim.getMinZ();
int maxX = claim.getMaxX();
int maxZ = claim.getMaxZ();

// Membership
boolean inside  = claim.contains(blockX, blockZ);
boolean allowed = claim.isTrusted(playerId);    // true for owner too

// Trusted players (immutable snapshot)
Set<UUID> trusted = claim.getTrustedPlayers();  // does NOT include the owner
```

---

## Threading notes for API consumers

`findAt()` and `contains()` are safe to call from **any thread** — they are lock-free reads on a `ConcurrentHashMap`.

`createClaim()` and `deleteClaim()` may be called from any thread. Their synchronised critical section is lightweight (~microseconds).

Never pass `Claim`, `Location`, or any Bukkit object to an async thread in your own plugin. Capture primitives (UUID, int coordinates, String world name) before dispatching async work:

```java
// CORRECT
final UUID ownerId = claim.getOwnerId();
plugin.scheduler().runAsync(() -> myDb.save(ownerId, ...));

// WRONG — do not capture Bukkit objects for async use
plugin.scheduler().runAsync(() -> myDb.save(claim.getOwnerId(), ...));
// The Claim object itself is safe, but Location / World etc. are not.
```

---

## SchedulerAdapter API

You can borrow RegionWeave's scheduler adapter for your own tasks, avoiding the need to detect Folia yourself:

```java
SchedulerAdapter scheduler = regionWeave.scheduler();

// Run on the main / global-region thread
scheduler.runSync(() -> { ... });

// Run async (I/O, database)
scheduler.runAsync(() -> { ... });

// Run on the thread that owns a specific location (required on Folia)
scheduler.runAtLocation(location, () -> { ... });

// Run on the thread that owns an entity's current chunk
scheduler.runAtEntity(entity, () -> { ... });
```

---

## Upcoming API features (v0.2.0)

- `ClaimCreateEvent` and `ClaimDeleteEvent` — Bukkit events fired before and after claim changes
- `ClaimTrustEvent` — fired when trust is added or removed
- Maven artifact: `dev.regionweave:regionweave-api`
- `ClaimManager.createClaim` returning `CompletableFuture<Claim>`
