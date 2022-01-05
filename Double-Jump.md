This page will cover details on how to completely customize the double-jumps system in extensions

>**Page Index**:
> 1. [What are double jumps?](Double-Jumps#what-are-double-jumps)
> 2. [Components](Double-Jumps#components)
> 3. [Items](Double-Jumps#items)
> 4. [Scoreboards](Double-Jumps#scoreboards)
---

# What are double jumps?
Double jumps are a simple but fun mechanic in games, where players would be able to jump twice in air as a mean to get launched into the air with a velocity. 

Each player will have a specific amount of double jumps in each game, with a cooldown between using them.

# Configuration
| Field | Description |
|--|--|
| Enabled | Whether should double jumps be enabled in this extension or not |
| DefaultAmount | The amount of double-jumps each player starts with when the game starts |
| CooldownBetween | The cooldown between double jumps |
| PlaySoundOnJump | A [sound](https://javadoc.io/static/com.github.cryptomorin/XSeries/8.5.0/com/cryptomorin/xseries/XSound.html#enum-constant-summary) to play when the player double jumps. Can be `null`. |
| DoubleJumpItems | Items which double-jump the player when they left/right click on them. See `Items` below. |
| LaunchVelocity | The velocity which controls how the player is launched. See [Understand vectors](Understand-vectors#Useful-resources) for more information. |

# Items
Represents items which, if available, double jump the player when they right/left click with them.

**There are 2 sections of these items**:

 1. **OnAvailable**: This item takes the slot when the player can double-jump
 2. **OnUnavailable**: This item takes the slot when the player cannot double jump, either because of running out of double jumps, or because they must wait for the cooldown.

For information on items format, see the [items](Configuration-Specs#items) section.

| Field | Description |
|--|--|
| Enabled | Whether should these items be enabled or not |
| Slot | The slot in which these items should be in |
| OnAvailable | See above |
| OnUnavailable | See above |

# Scoreboards
Double jumps introduces the following placeholder: `{double_jumps}`. This placeholder will represent the amount of double jumps the player has.