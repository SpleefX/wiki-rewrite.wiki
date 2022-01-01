This page's purpose is to be a reference to how certain configuration formats should be formatted. This includes the available fields, the required ones, and a description of each.

## Items
| Field | Type | Required | Description | Notes |
|--|--|--|--|--|
| Type | [String](https://symfony.com/doc/current/components/yaml/yaml_format.html#strings) | ✔️ | The item type | [See list here](https://javadoc.io/static/com.github.cryptomorin/XSeries/8.5.0/com/cryptomorin/xseries/XMaterial.html#enum-constant-summary) |
| DisplayName | [String](https://symfony.com/doc/current/components/yaml/yaml_format.html#strings) | ❌ | The display name | Accepts color codes with `&` |
| Lore | [String List](https://symfony.com/doc/current/components/yaml/yaml_format.html#collections) | ❌ | The item lore | Accepts color codes with `&` |
| Count | [Integer](https://symfony.com/doc/current/components/yaml/yaml_format.html#numbers) | ❌ | The item amount | Defaults to 1 |
| Enchantments | [String List](https://symfony.com/doc/current/components/yaml/yaml_format.html#collections) | ❌ | The item enchantments | **Format**: [ENCH](https://javadoc.io/static/com.github.cryptomorin/XSeries/8.5.0/com/cryptomorin/xseries/XEnchantment.html#enum-constant-summary):LEVEL |
| ItemFlags | [String List](https://symfony.com/doc/current/components/yaml/yaml_format.html#collections) | ❌ | [The item flags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html#enum-constant-summary) |  |
| Unbreakable | [Boolean](https://symfony.com/doc/current/components/yaml/yaml_format.html#booleans) | ❌ | Does item lose durability or not | Defaults to `false` |
| Skull | [String](https://symfony.com/doc/current/components/yaml/yaml_format.html#strings) | ❌ | A [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) of the player skull | Can use `TextureValue` below to provide non-Mojang skull |
| TextureValue | [String](https://symfony.com/doc/current/components/yaml/yaml_format.html#strings) | ❌ | `Value` of the texture | [Example](https://i.imgur.com/UCflw37.png) |
| TeamColor | [Boolean](https://symfony.com/doc/current/components/yaml/yaml_format.html#booleans) | ❌ | Should the item take the color of the team if applicable (for example, leather armor) | Only works in team arenas |

**Example**  (Double Jump item)
```yml
OnAvailable:
  Type: feather
  DisplayName: '&a&lDouble Jump'
  Lore: 
    - ''
    - '&eRight click &ato double jump'
  Count: 1
  Enchantments:
  - ARROW_INFINITE:1
  ItemFlags:
  - hide_enchants
  Skull: null
  TextureValue: null
  Unbreakable: false
  TeamColor: false
```