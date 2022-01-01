SpleefX comes with a pre-defined list of teams. It is possible to add, remove or modify them through `teams.yml`.

## Setting up teams
- Run /`<mode>` teams `<arena>` (e.g. /spleef teams test)
- Select the teams
- Set spawn-points for each team.

## Team properties
| Field | Type | Required | Description  | Notes |
|--|--|--|--|--|
| Key | [String](https://symfony.com/doc/current/components/yaml/yaml_format.html#strings) | ✔️ | A unique key for this team | Must not contain whitespace. |
| DisplayName | [String](https://symfony.com/doc/current/components/yaml/yaml_format.html#strings) | ✔️ | The team's display name | Accepts color codes with `&`
| Color| [Dye Color](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html#enum-constant-summary) | ✔️ | The dye color representing this team. | On 1.8.X, gray is `SILVER` and not `LIGHT_GRAY`.
| ChatColor | [Chat Color](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/ChatColor.html#enum-constant-summary) | ✔️ | The chat color representing this team |
| ItemOnSelectionGUI| [Material](https://javadoc.io/static/com.github.cryptomorin/XSeries/8.5.0/com/cryptomorin/xseries/XMaterial.html#enum-constant-summary) | ✔️ | The item to represent this team in the selection GUI |
