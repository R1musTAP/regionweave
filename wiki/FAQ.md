# FAQ & Troubleshooting

---

## General questions

### Does RegionWeave work on Paper and Spigot too, or only Folia?

Yes — the same jar works on all three. RegionWeave detects the server type at startup and activates the correct scheduling backend automatically. On Paper and Spigot, it behaves like a standard single-threaded plugin. On Folia, it uses the regionalized scheduling APIs.

### My server is Paper. Do I gain anything over GriefPrevention?

The protection logic is equivalent in this release. The main advantage comes when you migrate to Folia: you won't need to replace your claim plugin or risk data loss from a migration.

### Can players claim in the Nether and the End?

Yes. Claims are per-world. A player can claim the same chunk coordinates in `world`, `world_nether`, and `world_the_end` independently — these are treated as separate claims.

### Is there a claim limit per player?

Not in v0.1.0. A configurable `max-claims-per-player` option is planned for v0.2.0.

### Can I claim multiple chunks at once?

Not yet. Rectangle-selection claiming (gold shovel style) is planned for v0.2.0.

---

## Installation issues

### The plugin doesn't appear in `/plugins`

- Confirm Java 21 or newer is installed: `java -version`
- Confirm the server is Paper/Folia/Spigot **1.21.4 or newer**
- Check the server console for errors during startup
- Make sure you are using the correct jar — the file should be named `RegionWeave-x.x.x.jar` (no `-plain` suffix)

### `InvalidDescriptionException: authors are of wrong type`

You are running a Paper version that strictly validates `plugin.yml`. This was fixed in RegionWeave v0.1.0 (the `authors` field must be a YAML list). Make sure you have the latest release.

### The plugin loads but claims aren't saving

Check the console for lines starting with `[RegionWeave] Failed to...`. Common causes:

1. **Permissions:** the server process doesn't have write access to `plugins/RegionWeave/`
2. **Disk full:** no space to create `claims.db`
3. **Corrupted database:** delete `claims.db` and restart (all claims will be lost — back up first)

---

## Runtime issues

### I made a claim but players can still grief

- Check that the chunk coordinates match. Use `/claim info` while standing in the exact block that was broken to confirm you're inside the claim boundary.
- The player may have `regionweave.admin` permission. Check their permission groups.
- If you're on Folia, confirm the console shows `FOLIA mode` and not `PAPER mode`.

### `/claim` says "That area overlaps an existing claim" but there's nothing here

Use `/claim info` to see who owns the claim. On rare occasions a claim may survive a `/claim unclaim` failure (storage rollback) — use `/claim unclaim` again after confirming you're inside the claim.

### Protection messages appear but the action isn't actually cancelled

Another plugin may be un-cancelling the event at a lower priority after RegionWeave sets `cancelled = true`. RegionWeave uses `EventPriority.HIGH`. If you have another anti-grief plugin, check for conflicts.

### The plugin is slow to start (claims take a long time to load)

Claim loading is asynchronous and should not block the server thread. If you see the console freeze, it's likely a different plugin. For large databases (100,000+ claims), consider migrating to MySQL when it becomes available.

---

## Folia-specific issues

### `RegionWeave enabled in PAPER mode` on a Folia server

This means the Folia detection probe failed. Possible causes:
- The Folia jar you're using is an unofficial build that doesn't include `io.papermc.paper.threadedregions.RegionizedServer`
- A plugin is remapping class names at startup (rare)

Open an issue with your Folia version and server startup log.

### Claims work but I see `NullPointerException` in the log referencing RegionWeave

Please [open a GitHub issue](https://github.com/R1musTAP/regionweave/issues) with the full stack trace and your server software version.

---

## Getting help

1. Check this wiki first.
2. Search [existing GitHub issues](https://github.com/R1musTAP/regionweave/issues).
3. If your issue isn't listed, open a new issue with:
   - Your server software and version (e.g. `Paper 1.21.4 build 123`)
   - Java version (`java -version`)
   - The full console output from startup
   - Steps to reproduce the problem
