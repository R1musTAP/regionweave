# Configuration

RegionWeave generates its configuration files in `plugins/RegionWeave/` on first startup.

---

## config.yml

```yaml
# RegionWeave configuration
# Documentation: https://github.com/R1musTAP/regionweave/wiki/Configuration

debug: false

# Database settings
storage:
  type: sqlite        # sqlite | mysql | postgres (mysql/postgres coming soon)
  sqlite:
    file: claims.db   # path relative to the plugin data folder
```

### Options

#### `debug`

| Type | Default |
|------|---------|
| `boolean` | `false` |

When `true`, RegionWeave logs verbose information to the console: claim lookups, scheduler dispatches, and storage operations. Enable this when diagnosing issues; leave it off in production (significant log spam on busy servers).

---

#### `storage.type`

| Type | Default | Accepted values |
|------|---------|-----------------|
| `string` | `sqlite` | `sqlite` |

Selects the storage backend. MySQL and PostgreSQL are planned for a future release. Changing this value after claims have been created requires a manual data migration.

---

#### `storage.sqlite.file`

| Type | Default |
|------|---------|
| `string` | `claims.db` |

Path to the SQLite database file, relative to `plugins/RegionWeave/`. The file is created automatically if it does not exist. Supports subdirectories, e.g. `data/claims.db`.

---

## messages.yml

All player-facing messages are stored in `messages.yml`. You can edit any message freely; changes take effect after `/reload` or a server restart.

**Colour codes:** Use `&` followed by a colour code character (e.g. `&a` = green, `&c` = red). Full list: [Minecraft Formatting Codes](https://minecraft.wiki/w/Formatting_codes).

```yaml
prefix: "&8[&6RegionWeave&8] &r"
plugin-enabled: "&aRegionWeave enabled in {environment} mode."
plugin-disabled: "&cRegionWeave disabled."

# Claim command feedback
claim-created: "&aClaim created! This chunk is now protected."
claim-already-exists: "&cYou already own a claim in this chunk."
claim-overlap: "&cThat area overlaps an existing claim."
claim-storage-error: "&cInternal storage error. Please try again."
claim-deleted: "&aClaim removed."
claim-not-found: "&cNo claim found here."
claim-not-owner: "&cYou do not own this claim."
claim-trust-added: "&a{player} can now build in your claim."
claim-trust-removed: "&c{player} can no longer build in your claim."
claim-trust-already: "&e{player} is already trusted."
claim-trust-not-trusted: "&e{player} is not trusted."
claim-player-not-found: "&cPlayer not found."
claim-no-claims: "&eYou have no claims."

# Protection messages
protect-break: "&cYou cannot break blocks in this claim."
protect-place: "&cYou cannot place blocks in this claim."
protect-interact: "&cYou cannot interact with blocks in this claim."
```

### Available placeholders

| Placeholder | Available in |
|-------------|-------------|
| `{environment}` | `plugin-enabled` |
| `{player}` | `claim-trust-added`, `claim-trust-removed`, `claim-trust-already`, `claim-trust-not-trusted` |

> **Note:** Dynamic message loading from `messages.yml` is planned for **v0.2.0**. In the current release messages are defined in the file for reference, but the plugin uses its own built-in defaults.

---

## Reloading

There is no `/rw reload` command yet (planned for v0.2.0). To apply configuration changes, restart the server.
