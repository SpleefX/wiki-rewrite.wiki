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
- `/mode joingui`
- `/mode list`
- `/mode leave`
- `/mode forcestart`
- `/mode stats [player=self]`
- `/spleefx balance`

**Admin commands**
- `/spleefx convertdata <new storage type>`
- `/spleefx debug [-local]`
- `/spleefx debugplayer <player>`
- `/spleefx luckperms <group>`
- `/spleefx reload`
- `/spleefx coins add <player> <amount>`
- `/spleefx coins set <player> <amount>`
- `/spleefx coins take <player> <amount>`
- `/spleefx coins reset <player>`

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