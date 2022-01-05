This page will cover how to configure and use the triple arrows ability in bow spleef.

Triple arrows can be edited in `/SpleefX/extensions/standard/bow_spleef.yml`, `TripleArrows` section.

## Configuration
| Field | Description |
|--|--|
| Enabled | Whether is the ability enabled at all |
| DefaultAmount | The amount of triple-arrows each player gets to use |
| ActionsToTrigger | The actions that are done in order to trigger the ability. See [this](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/Action.html) for allowed values. |
| RequiredMaterials | The materials in which the player has to execute the above action with in order to trigger the ability. See [this](https://javadoc.io/static/com.github.cryptomorin/XSeries/8.5.0/com/cryptomorin/xseries/XMaterial.html#enum-constant-summary) for allowed values|
| Cooldown | The ability cooldown use. |

## Scoreboards
Triple arrows introduces the following placeholder: `{triple_arrows}`. This placeholder will represent the amount of triple-arrows the player can use.

## Permissions
It is possible to give permission nodes that override the default number of triple arrows a player has.

To do so, use the permission node: `spleefx.bow_spleef.triple_arrows.<amount>`