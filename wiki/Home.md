# RegionWeave Wiki

**RegionWeave** is a thread-safe land-claims plugin for Minecraft 1.21.4+, built natively for **Folia**, with full compatibility for Paper and Spigot.

---

## Why RegionWeave?

Legacy claim plugins (GriefPrevention, WorldGuard) were designed around Bukkit's single-threaded model. On Folia — which ticks different world regions on separate threads in parallel — those plugins suffer race conditions, deadlocks, or simply crash.

RegionWeave solves this with a scheduler abstraction layer that routes every task to the correct region thread automatically, so your protection is correct regardless of the server software running beneath it.

| Feature | RegionWeave | GriefPrevention | WorldGuard |
|---------|:-----------:|:---------------:|:----------:|
| Folia native support | ✅ | ❌ | ❌ |
| Thread-safe claim index | ✅ | ❌ | ❌ |
| SQLite storage | ✅ | ✅ | ✅ |
| Chunk-based claims | ✅ | ✅ | ❌ |
| Explosion protection | ✅ | ✅ | ✅ |
| Trust system | ✅ | ✅ | ✅ |

---

## Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Requirements and setup steps |
| [Commands](Commands) | Full command reference |
| [Permissions](Permissions) | Permission nodes |
| [Configuration](Configuration) | config.yml and messages.yml reference |
| [Storage](Storage) | Database backends (SQLite, MySQL coming soon) |
| [Folia Compatibility](Folia-Compatibility) | How thread safety works under the hood |
| [Developer API](Developer-API) | Integrate RegionWeave into your own plugin |
| [FAQ & Troubleshooting](FAQ) | Common issues and solutions |

---

## Quick start

```
1. Drop RegionWeave-x.x.x.jar into plugins/
2. Restart the server
3. Stand in a chunk and run /claim
```

That's it. The chunk you're standing in is now protected.

---

## Version

Current release: **0.1.0**  
Supported servers: Paper 1.21.4+, Folia 1.21.4+, Spigot 1.21.4+  
Java required: **21+**
