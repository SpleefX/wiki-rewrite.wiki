SpleefX provides a nice feature that allows you to effectivly *extend* the plugin, called extensions.

Extensions are basically custom game modes, just like spleef and splegg, that have settings to configure so that they provide a different gameplay.

Every arena belongs to an extension, and disabling an extension will subsequently disable all arenas that belong to it.

Extensions are managed through files and commands:
- **Standard extensions (spleef, bow spleef and splegg)** belong to `/extensions/standard/`
- **Custom extensions** belong to `/extensions/custom/`

## Create extensions
To create an extension, do the following:
1. Copy the `-example-mode.yml` in /extensions/custom/ to another file, for example `hello.yml`
2. Configure the file and make sure that the `Key`, `DisplayName`, and `ExtensionCommands` are unique. Feel free to edit other settings.
3. Save the file, then either restart the server or load/reload the extension with `/spleefx extensions [re]load <extension>`

## Extension configuration
| Field | Type | Description |
|--|--|--|
| Enabled | Boolean | Is the extension enabled or not |
| Key | String | A unique key to the extension. Must only contain alphanumeric characters and underscores. |
| DisplayName | String | The extension's display name |
| ChatPrefix | String | The extension's prefix in chat messages |
| SnowballSettings | A map of settings | Modify the functionality of snowballs |
| RunCommandsForFFAWinners | Map of integer to list of string | The [rewards](Rewards) given to winners in FFA arenas. |
| RunCommandsForTeamWinners | Map of integer to list of string | The [rewards](Rewards) given to winners in team arenas |
| GivePotionEffects | A list of [potions](Configuration-Specs#potions) |  |
| PreventItemDropping | Boolean | Should players be able to drop items (i.e. press Q) |
| GiveDroppedItems | Boolean | Should destroyed items or blocks instantly go to the player's inventory or not |
| DoubleJump | Map of settings | Double jump settings |
| ItemsToAdd | Map of integers (slots) to [items](Configuration-Specs#items) | Items to give to players. |
| ArmorToAdd | Map of armor slots to [items](Configuration-Specs#items) | The armor to give to players |
| GameTitles | Map of settings | Title settings |
| Signs | List of strings | The display of signs. |
| WaitingMode | [Game mode](Configuration-Specs#game-mode) |  The game-mode players are put in while in the lobby |
| IngameMode | [Game mode](Configuration-Specs#game-mode) |  The game-mode players are put in while playing |
| CancelledDamageInWaiting | List of [damage causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html#enum-constant-summary) | Damages to be cancelled while waiting |
| CancelledDamageInGame | List of [damage causes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html#enum-constant-summary) | Damages to be cancelled while playing |
| ExtensionCommands | List of strings | The unique commands of the extension, e.g. `/spleef arena`, where `spleef` is the extension command |
| AllowedCommands | List of strings | The commands that may be executed in-game |
| Scoreboard | Map of settings | Scoreboard settings |
| QuitItem | An extended version of [item](Configuration-Specs#items) | The item that makes players leave when right clicked in the lobby. |
| GracePeriod | Map of settings | The grace period settings |
| DenyOpeningContainers | Boolean | Should players be able to open containers or not |
| DenyCrafting | Boolean | Should players be able to craft items or not |
| RunCommandsWhenGameFills | List of strings | Commands to run when the game starts countdown. |
| RunCommandsWhenGameStarts | List of strings | Commands to run when the game starts. |
| RemoveBlocksWhenPunched | List of [materials](https://javadoc.io/doc/com.github.cryptomorin/XSeries/latest/com/cryptomorin/xseries/XMaterial.html#enum-constant-summary) | Blocks that should be instantly removed when a player punches them with their fist. |
| CustomDrops | Map of [materials](https://javadoc.io/doc/com.github.cryptomorin/XSeries/latest/com/cryptomorin/xseries/XMaterial.html#enum-constant-summary) to list of [items](Configuration-Specs#items) | Override block drops |
| RunCommandsOnTeamWin | List of strings | Commands to run when a team wins. Accepts `{team}` as placeholder. |
| RunCommandsOnTeamLose | List of strings | Commands to run when a team loses. Accepts `{team}` as placeholder. |
| PlayersBlockProjectiles | Boolean | Can players block projectiles or not. Useful to prevent spectators from interfering in the game |