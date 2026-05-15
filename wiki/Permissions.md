# Permissions

RegionWeave uses two permission nodes. Both are compatible with LuckPerms, PaperPermissions, and any other permissions plugin.

---

## Permission nodes

### `regionweave.claim`

Grants access to the `/claim` command and all its subcommands.

| Property | Value |
|----------|-------|
| Default | `true` (all players) |
| Inherited by | `regionweave.admin` |

**Grants:**
- `/claim` — create a claim
- `/claim unclaim` — delete own claim
- `/claim info` — view claim information
- `/claim trust <player>` — trust a player in own claim
- `/claim untrust <player>` — revoke trust in own claim
- `/claim list` — list own claims

---

### `regionweave.admin`

Grants all `regionweave.claim` capabilities plus administrative bypass.

| Property | Value |
|----------|-------|
| Default | `op` |

**Additional grants over `regionweave.claim`:**
- Build, break, and interact inside **any** claim without restriction
- `/claim unclaim` on claims owned by other players
- `/claim trust` / `/claim untrust` in claims owned by other players

---

## LuckPerms setup examples

**Give all players claim access (already the default):**
```
/lp group default permission set regionweave.claim true
```

**Give a moderator group admin bypass:**
```
/lp group moderator permission set regionweave.admin true
```

**Revoke claim creation from a group (e.g. new players):**
```
/lp group newplayer permission set regionweave.claim false
```

---

## Permission inheritance

```
regionweave.admin
  └─ inherits ─► regionweave.claim
```

Granting `regionweave.admin` automatically grants `regionweave.claim`.
