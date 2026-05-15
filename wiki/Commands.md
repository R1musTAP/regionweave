# Commands

All RegionWeave functionality is accessed through the `/claim` command (alias: `/c`).

---

## Command overview

| Command | Description | Permission |
|---------|-------------|------------|
| `/claim` | Claim the chunk you are standing in | `regionweave.claim` |
| `/claim unclaim` | Remove your claim in the current chunk | `regionweave.claim` |
| `/claim info` | Show information about the current claim | `regionweave.claim` |
| `/claim trust <player>` | Allow a player to build in your claim | `regionweave.claim` |
| `/claim untrust <player>` | Revoke a player's build access | `regionweave.claim` |
| `/claim list` | List all your claims | `regionweave.claim` |
| `/claim help` | Show command usage | `regionweave.claim` |

---

## Detailed reference

### `/claim`

Claims the 16×16 chunk you are currently standing in. The claim spans the full Y range (bedrock to build limit).

**Usage:**
```
/claim
```

**Example output:**
```
✔ Claim created! This chunk is now protected.
```

**Failure cases:**
- The chunk overlaps an existing claim → `That area overlaps an existing claim.`
- Storage error → `Internal storage error. Please try again.`

---

### `/claim unclaim`

Removes the claim in the chunk you are standing in. You must be the claim owner (admins with `regionweave.admin` can unclaim any claim).

**Usage:**
```
/claim unclaim
```

**Example output:**
```
✔ Claim removed.
```

**Failure cases:**
- Not standing in a claim → `You are not standing in a claim.`
- Not the owner → `You do not own this claim.`

---

### `/claim info`

Displays details about the claim at your current location.

**Usage:**
```
/claim info
```

**Example output:**
```
--- Claim Info ---
Owner: Steve
World: world
Bounds: (-32, 48) to (-17, 63)
Trusted: Alex, Notch
```

If the area is unclaimed:
```
This area is unclaimed.
```

---

### `/claim trust <player>`

Grants another player the ability to break blocks, place blocks, and interact with containers inside your claim.

**Usage:**
```
/claim trust <player>
```

**Arguments:**

| Argument | Description |
|----------|-------------|
| `player` | Name of an online or previously-seen player |

**Example:**
```
/claim trust Alex
```
```
✔ Alex can now build in your claim.
```

**Failure cases:**
- Not standing in a claim → `You are not standing in a claim.`
- Not the owner → `You do not own this claim.`
- Player not found → `Player not found.`
- Already trusted → `Alex is already trusted.`

---

### `/claim untrust <player>`

Revokes a previously trusted player's access.

**Usage:**
```
/claim untrust <player>
```

**Example:**
```
/claim untrust Alex
```
```
✔ Alex can no longer build in your claim.
```

**Failure cases:**
- Player was not trusted → `Alex is not trusted in this claim.`

---

### `/claim list`

Lists all claims you own, showing their world, coordinates, and a short ID.

**Usage:**
```
/claim list
```

**Example output:**
```
Your claims (2):
  a3f8c1d2 — world (0, 0) to (15, 15)
  b7e2a901 — world_nether (-32, 48) to (-17, 63)
```

---

## Admin commands

Players with the `regionweave.admin` permission can:

- `/claim unclaim` — remove **any** claim, regardless of ownership
- `/claim trust` / `/claim untrust` — manage trust in **any** claim
- Bypass protection entirely (build/break/interact in any claim)

---

## Tab completion

All subcommand names and online player names are tab-completed automatically.

```
/claim <TAB>           → unclaim, info, trust, untrust, list, help
/claim trust <TAB>     → online player names
/claim untrust <TAB>   → online player names
```
