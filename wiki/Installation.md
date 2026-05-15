# Installation

## Requirements

| Requirement | Version |
|-------------|---------|
| Java | **21 or newer** |
| Server software | Paper 1.21.4+, Folia 1.21.4+, or Spigot 1.21.4+ |
| Disk space | ~15 MB (SQLite JDBC driver is bundled) |

> **Note:** Spigot is supported but runs in a degraded compatibility mode. Paper or Folia are strongly recommended for production servers.

---

## Download

Download the latest `RegionWeave-x.x.x.jar` from the [Releases page](https://github.com/R1musTAP/regionweave/releases).

> Always download from the official GitHub releases. Do not use third-party mirrors.

---

## Installing the plugin

1. Stop your server if it is running.
2. Copy `RegionWeave-x.x.x.jar` into your server's `plugins/` folder.
3. Start the server.
4. Confirm the plugin loaded correctly by checking the console:

**Paper:**
```
[RegionWeave] RegionWeave enabled in PAPER mode.
[RegionWeave] Loaded 0 claim(s) from storage.
[RegionWeave] Claims loaded — protection and commands are active.
```

**Folia:**
```
[RegionWeave] RegionWeave enabled in FOLIA mode.
[RegionWeave] Loaded 0 claim(s) from storage.
[RegionWeave] Claims loaded — protection and commands are active.
```

**Spigot** (+ additional warning):
```
[RegionWeave] WARNING: RegionWeave is running in Spigot compatibility mode. ...
[RegionWeave] RegionWeave enabled in SPIGOT mode.
```

---

## First-time configuration

On first startup, RegionWeave creates:

```
plugins/
└── RegionWeave/
    ├── config.yml      ← main configuration
    ├── messages.yml    ← player-facing messages  (coming in a future release)
    └── claims.db       ← SQLite database (created on first use)
```

The default configuration works out of the box for most servers. See the [Configuration](Configuration) page for all available options.

---

## Updating

1. Stop the server.
2. Replace the old jar with the new one in `plugins/`.
3. Start the server.

RegionWeave performs automatic database migrations on startup — you do not need to touch the database manually.

---

## Uninstalling

1. Stop the server.
2. Remove `RegionWeave-x.x.x.jar` from `plugins/`.
3. Optionally delete the `plugins/RegionWeave/` folder to remove all data.

> **Warning:** Deleting `plugins/RegionWeave/claims.db` permanently removes all claim data. Back it up first if you plan to reinstall later.

---

## Building from source

See the [README](https://github.com/R1musTAP/regionweave#building-from-source) for build instructions.
