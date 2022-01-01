Spectating is a feature that allows players who lost to further spectate the match and take the point-of-view of alive players.

Spectating can be fully configured in `spectator-settings.yml`

## Configuration
| Field | Type | Description |
|--|--|--|
| Enabled | Boolean | Is spectating enabled |
| GameMode | [Game mode value](Configuration-Specifications#game-mode) | The game-mode of the spectator |
| SpectatePlayerMenu | GUI | The spectating GUI display |
| SpectatingActionBar | Action bar | Action bar that appears when the spectator takes the POV of another |
| SpectateItem | [Item](Configuration-Specifications#items) with a `Slot` | The item that the player gets to display the GUI |
| ExitSpectatingItem | [Item](Configuration-Specifications#items) with a `Slot` | The item that the player gets to exit the match |
| GivePotionEffects | List of [Potions](Configuration-Specifications#potions) | The potions to give to the spectator |

## Reloading
Configuration must be reloaded with `/spleefx reload`.