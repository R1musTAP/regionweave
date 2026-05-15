# Storage

RegionWeave persists claim data in a relational database. All storage access is performed asynchronously — the server thread is never blocked by I/O.

---

## SQLite (default)

SQLite is a self-contained, file-based database. No external server is required.

**When to use SQLite:**
- Single-server setups
- Servers with fewer than ~10,000 claims
- Any setup where simplicity is preferred over scalability

### Configuration

```yaml
storage:
  type: sqlite
  sqlite:
    file: claims.db
```

The database file is created at `plugins/RegionWeave/claims.db` by default. You can change the path to any relative location inside the plugin data folder.

### Database schema

```sql
CREATE TABLE claims (
    id        TEXT PRIMARY KEY,   -- UUID as string
    owner_id  TEXT NOT NULL,      -- UUID of the owning player
    world     TEXT NOT NULL,      -- world name
    min_x     INTEGER NOT NULL,
    min_z     INTEGER NOT NULL,
    max_x     INTEGER NOT NULL,
    max_z     INTEGER NOT NULL
);

CREATE TABLE claim_trust (
    claim_id  TEXT NOT NULL,
    player_id TEXT NOT NULL,
    PRIMARY KEY (claim_id, player_id),
    FOREIGN KEY (claim_id) REFERENCES claims(id) ON DELETE CASCADE
);
```

### Backups

Stop the server, then copy `plugins/RegionWeave/claims.db` to a safe location. SQLite databases are single files — any file copy tool works.

For live backups without stopping the server, use:
```bash
sqlite3 plugins/RegionWeave/claims.db ".backup backup.db"
```

---

## MySQL / PostgreSQL (planned — v0.3.0)

Multi-server (BungeeCord / Velocity) setups and servers with very high claim counts will be able to use a shared MySQL or PostgreSQL backend in a future release.

The configuration will look like:

```yaml
storage:
  type: mysql
  mysql:
    host: localhost
    port: 3306
    database: regionweave
    username: rw_user
    password: secret
    pool-size: 5
```

---

## Threading guarantee

> **All storage calls happen on an async thread.**

RegionWeave never reads from or writes to the database on the main server thread (or a region thread on Folia). The call chain is always:

```
Command / Event handler  →  in-memory index (instant)
                          ↘  runAsync  →  SqliteBackend  →  commit
                                       ↘  callback  →  runSync  →  player message
```

If the async save fails, RegionWeave rolls back the in-memory state so the index stays consistent with the database.
