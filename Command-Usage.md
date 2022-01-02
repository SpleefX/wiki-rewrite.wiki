This page will cover information on using commands, with examples and extra details wherever needed.

| Type | Command |
|--|--|
| Main command | /spleefx |
| Spleef command | /spleef |
| Bow spleef command | /bowspleef |
| Splegg command | /splegg |

# Overview
**Things to know**:
- `<parameter>` means the parameter is required
- `[parameter]` means the parameter is optional
- `[-parameter]` means the parameter is an optional switch. For example, `[-local]` means you can optionally add `-local` to your command (in which the switch has certain behavior), or simply not to.
- `a|b|c` means the parameter only accepts `a`, `b` or `c` as values.
- `/mode` means that this command is mode-specific, for example `/spleef` or `/bowspleef`.
---

**User commands**
- [`/mode join [arena]`](#mode-join-arena)
- [`/mode joingui`](#mode-joingui)
- [`/mode list`](#mode-list)
- [`/mode leave`](#mode-leave)
- [`/mode forcestart`](#mode-forcestart)
- [`/mode stats [player=self]`](#mode-stats-playerself)
- [`/spleefx balance [player=self]`](#spleefx-balance-playerself)

**Admin commands**
- [`/spleefx convertdata <new storage type>`](#spleefx-convertdata-new-storage-type)
- [`/spleefx debug [-local]`](#spleefx-debug--local)
- [`/spleefx debugplayer <player>`](#spleefx-debugplayer-player)
- [`/spleefx luckperms <group>`](#spleefx-luckperms-group)
- [`/spleefx reload`](#spleefx-reload)
- [`/spleefx coins add <player> <amount>`](#spleefx-coins-add-player-amount)
- [`/spleefx coins set <player> <amount>`](#spleefx-coins-set-player-amount)
- [`/spleefx coins take <player> <amount>`](#spleefx-coins-take-player-amount)
- [`/spleefx coins reset <player>`](#spleefx-coins-reset-player)

**Arena commands**
- `/mode arena create <key> <ffa|teams> <arena display name>`
- `/mode arena remove <arena key>`
- `/mode arena settings <arena key>`
- `/mode arena settings <arena key> <option> <value>`
- `/mode arena lobby <arena key>`
- `/mode arena removelobby <arena key>`
- `/mode arena powerupscenter <arena key>`
- `/mode arena finishingloc <arena key>`
- `/mode arena spawnpoint <arena key> <team or player no.>`
- `/mode arena regenerate <arena key>`

**More arena commands**
- `/mode editbuilding <arena key>`
- `/mode powerups <arena key>`
- `/mode schedule add <arena key> <seconds> <command>`
- `/mode schedule list <arena key>`
- `/mode teams add <arena key> <team>`
- `/mode teams remove <arena key> <team>`
- `/mode teams list <arena key>`
- `/mode whydisabled <arena key>`

**Splegg commands**
- `/splegg materials add <arena key> <material>`
- `/splegg materials remove <arena key> <material>`
- `/splegg materials list <arena key>`

**Extension commands**
- `/spleefx extensions load <extension>`
- `/spleefx extensions reload <extension>`
- `/spleefx extensions enable <extension>`
- `/spleefx extensions disable <extension>`
- `/spleefx extensions toggle <extension>`

## User commands
### `/mode join [arena]`
**Permission**: `spleefx.<mode>.join`<br>
**Description**: Join an arena or find one<br>
**Arguments**:
- `[arena]`: The arena to join. If not specified, they will be sent to the most filled arena that still accepts players.

[↑ Back to top](#overview)

---

### `/mode joingui`
**Permission**: `spleefx.<mode>.joingui`<br>
**Description**: Displays the join GUI for the player<br>

[↑ Back to top](#overview)

---

### `/mode list`
**Permission**: `spleefx.<mode>.listarenas`<br>
**Description**: List all the arenas in a specific mode<br>

[↑ Back to top](#overview)

---

### `/mode leave`
**Permission**: `spleefx.<mode>.leave`<br>
**Description**: Leave your current arena<br>

[↑ Back to top](#overview)

---

### `/mode forcestart`
**Permission**: `spleefx.<mode>.forcestart`<br>
**Description**: Bypass the arena countdown and start immediately<br>

[↑ Back to top](#overview)

---

### `/mode stats [player=self]`
**Permission**: `spleefx.<mode>.stats`<br>
**Description**: Display the stats GUI of the player<br>
**Arguments**:
- `[player]`: The player to view the statistics of. Defaults to the sender

[↑ Back to top](#overview)

---

### `/spleefx balance [player=self]`
**Permission**: `spleefx.balance`<br>
**Description**: See your balance<br>
**Arguments**:
- `[player]`: The player to view the balance of. Defaults to the sender

[↑ Back to top](#overview)

---

## Admin commands
### `/spleefx convertdata <new storage type>`
**Permission**: `spleefx.command.convertdata`<br>
**Description**: Converts the current storage type to a new format<br>
**Arguments**:
- `<new storage type>`: The new storage type, for example `MySQL`.

[↑ Back to top](#overview)

---

### `/spleefx debug [-local]`
**Permission**: `spleefx.admin.debug`<br>
**Description**: Generates a debug report that contains useful information about the server, plugin list, and configuration.<br>
**Arguments**:
- `[-local]`: Should the report be generated on https://spleefx.net or dumped to a local `debug.json` file.

[↑ Back to top](#overview)

---

### `/spleefx debugplayer <player>`
**Permission**: `spleefx.debugplayer`<br>
**Description**: Sends information about the player's current state (in arena, spectating, etc). Useful for debugging when players appear in a limbo state<br>
**Arguments**:
- `<player>`: The player to debug.

[↑ Back to top](#overview)

---

### `/spleefx luckperms <group>`
**Permission**: `spleefx.luckperms`<br>
**Description**: Gives all the default player permissions (join, leave, etc.) to the specified LuckPerms group.<br>
**Arguments**:
- `[group]`: The group to give permissions for

[↑ Back to top](#overview)

---

### `/spleefx reload`
**Permission**: `spleefx.admin.reload`<br>
**Description**: Reloads the plugin's configuration files. This command should always be preferred over a restart when possible.<br>

[↑ Back to top](#overview)

---

### `/spleefx coins add <player> <amount>`
**Permission**: `spleefx.admin.coins`<br>
**Description**: Give coins to the specified player<br>
**Arguments**:
- `<player>`: Player to give coins to
- `<amount>`: The amount of coins to give

[↑ Back to top](#overview)

---

### `/spleefx coins set <player> <amount>`
**Permission**: `spleefx.admin.coins`<br>
**Description**: Sets the coins of specified player to the given amount<br>
**Arguments**:
- `<player>`: Player to set coins for
- `<amount>`: The amount of coins

[↑ Back to top](#overview)

---

### `/spleefx coins take <player> <amount>`
**Permission**: `spleefx.admin.coins`<br>
**Description**: Takes coins from the specified player<br>
**Arguments**:
- `<player>`: Player to take coins from
- `<amount>`: The amount of coins to take

[↑ Back to top](#overview)

---

### `/spleefx coins reset <player>`
**Permission**: `spleefx.admin.coins`<br>
**Description**: Sets the player's coins to zero.<br>
**Arguments**:
- `<player>`: Player to reset coins for

[↑ Back to top](#overview)

## Arena commands