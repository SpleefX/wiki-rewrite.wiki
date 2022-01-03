# Editing messages
Most of the messages in SpleefX are editable through configuration files.

The file that contains the majority of messages is `messages.yml`.

Every message is documented, and supports color codes with `&`.

### Message modifiers
It is possible to prepend special formats (at the beginning) to a message to change how it is sent.

Current formats
| Format | Description | Example |
|--|--|--|
| `[CENTER]` | Centers the message in the player's text box | `[CENTER]Hello!` |
| `[noprefix]` | Sends the message with no prefix. | `[noprefix]Hello!` |
| `{}` | Set the message's content to `{}` to stop it from being sent | `{}` |

# Translations
Various languages have been added by the community to translate the plugin into as many languages as possible.

**Translations are available at [Crowdin](https://crowdin.com/project/spleefx)**. Contributions are welcome :)

 # Placeholders
 ## Player
 
| Placeholder | Description |
|--|--|
| `{player}` | The player's name |
| `{player_name}` | The player's name |
| `{player_displayname}` | The player's display name |
| `{player_health}` | The player's health |

**Note**: PlaceholderAPI placeholders are also supported 

 ---

## Team
| Placeholder | Description |
|--|--|
| `{team}` | The team's color + name, e.g `&cRed`. |
| `{team_color}` | The team's chat color, e.g `§c` |

 ---
 
## Location
 
| Placeholder | Description |
|--|--|
| `{x}` | The X of the location |
| `{y}` | The Y of the location |
| `{z}` | The Z of the location |
| `{world}` | The world name |

 ---
 
## Extension
 
| Placeholder | Description |
|--|--|
| `{extension}` | The extension's display name|
| `{extension_key}` | The extension key |
| `{extension_chat_prefix}` | The extension's chat prefix |
| `{extension_displayname}` | The extension's display name |
| `{extension_name}` | The extension's display name |
| `{extension_without_colors}` | The extension's display name without colors |

 ---
 
## Arena
 
| Placeholder | Description |
|--|--|
| `{arena}` | The arena's display name |
| `{arena_key}` | The arena key |
| `{arena_displayname}` | The arena's display name |
| `{arena_playercount}` | The arena player count |
| `{countdown}` | The current countdown, formatted as `mm:ss` |
| `{countdown_chat}` | The colored number of countdown, e.g `§c10` |
| `{countdown_value}` | The countdown number value |
| `{arena_time_left}` | The time left in the arena, formatted as `mm:ss` |
| `{arena_minimum}` | The arena's minimum player count |
| `{arena_maximum}` | The arena's maximum player count |
| `{arena_players_per_team}` | Players per team |
| `{arena_stage}` | The arena's stage, such as `§9Waiting` |
| `{arena_alive}` | The amount of players alive |

- All `extension` placeholders are supported as well.
 
 ---
 
## Splegg Upgrade
 
| Placeholder | Description |
|--|--|
| `{upgrade_key}` | The upgrade key |
| `{upgrade_displayname}` | The upgrade's display name |
| `{upgrade_price}` | The upgrade price |
| `{upgrade_delay}` | The upgrade delay |
