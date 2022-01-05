Leaderboards are a feature that allows top players to show-off their statistics in games.

**Leaderboards work only using PlaceholderAPI**: SpleefX hooks into PlaceholderAPI, and with some syntax, you can request `the 9th player in bow spleef wins`, as an example.

This allows for utmost support to other leaderboard plugins, as they may be fed the player name for example, to display

### PlaceholderAPI syntax
To request a leaderboard position, use the following syntax:
```
%spleefx_<statistic>_<position>:<request>:<game mode>
```
Let's break it down:
| Parameter | Description |
|--|--|
| `statistic` | The statistic to request the top players in. See values below. |
| `position` | The position of the player. `1` will get the #1st player, `2` will get the 2nd, etc. |
| `request` | What should the placeholder return. See values below. |
| `game mode` | In what game mode should the top players be retrieved. For example, Spleef would be `spleef`. To get players in ALL modes, use `global` |

**Statistics**
- `games_played`: The total amount of games played
- `wins`: The player wins
- `losses`: The player losses
- `draws`: The player draw matches
- `blocks_mined`: The blocks that were destroyed or mined
- `splegg_shots`: The number of splegg eggs shot.
- `bow_spleef_shots`: The number of bow spleef arrows shot.

**Requests**
- `name`: Returns the name of the player in that position
- `score`: Returns the score of the player in that position
- `format`: Returns a format specified in **config.yml -> Leaderboards -> Format**.
```yml
Format: "&6#{pos} &e{player} &7- &f{score}"
```


## Example: Leaderboards with HolographicDisplays

**Prerequisites**:
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
- [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)
- [Holographic Extensions](https://www.spigotmc.org/resources/holographicextension.18461/)

Create the holograms with the text as demonstrated in the screenshot below

(Text: `%spleefx_wins_1:global:format%`)

![Demo](https://i.imgur.com/2WF3kUo.png)

They should get translated as follows:

![Demo](https://i.imgur.com/RRanNW5.png)