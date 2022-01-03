Scoreboards are sidebars that appear on the right side of the player screen, and display information about the current game such as time remaining, players alive, etc.

![Example scoreboard](https://i.imgur.com/VOKP2mL.png)

Scoreboards are defined **per extension**. Each extension file (e.g. `spleef.yml`) defines a `Scoreboard` section, with each arena stage mapped to a template.

Scoreboards support [placeholders](Messages#Placeholders).

After editing, run `/spleefx reload` to apply changes. **Restarting does not work!**