This page will cover all information regarding getting SpleefX up and running on your Minecraft server.

## Prerequisites

1. Server version

| Server version | Supported by SpleefX |
|--|--|
| 1.8 - 1.8.3 | ❌ |
| 1.8.4 - 1.8.9 | ✔️ |
| 1.9.X | ❌ |
| 1.10.X | ❌ |
| 1.11.X | ❌ |
| 1.12.X | ✔️ |
| 1.13 - 1.13.1 | ❌ |
| 1.13.2 | ✔️ |
| 1.14.X | ✔️ |
| 1.15.X | ✔️ |
| 1.16.X | ✔️ |
| 1.17.X | ✔️ |
| 1.18.X | ✔️ |

2. WorldEdit, or any of its forks that runs on your Minecraft version.

## Installation
After making sure you have WorldEdit and a supported Minecraft version, follow the following steps:

 1. Download the latest version of SpleefX from [SpigotMC](https://spleefx.net/spigot).
 2. Drag and drop the **SpleefX-X.Y.Z.jar** in your **plugins** folder
 3. Restart your server

**Note**: Do *not* use PlugMan, PluginController, or any other plugin-cycle controlling plugins to load or reload SpleefX. These are known to cause bugs with a large variety of plugins due to the hacky ways they do to classloading to load or reload, and are very prone to causing bugs.