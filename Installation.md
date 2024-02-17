## Installation
### New World
1. In the world creation screen, locate the `More` tab at the top ribbon.
2. Click on `Data Packs`.
3. Click on `Open Pack Folder`.
4. Place the downloaded zip archive into the opened folder.
5. Drag the datapack, like a resourcepack, to the right side to enable it.
6. Click `Done` and proceed with your world generation.

### Existing World
1. Locate your world folder (usually in `.minecraft/saves/<world>`).
2. Open the world folder.
3. Open the `datapacks` folder.
4. Place the downloaded zip archive into this folder.
5. If you are still in the world, do `/reload`. Otherwise, enter your world as usual.

### Server
1. Locate your server folder.
2. Open the world folder (by default, it’s called `world`).
3. Open the `datapacks` folder.
4. Place the downloaded zip archive into this folder.
5. If the server is still running, do `/reload`. Otherwise, start the server as usual.

## Uninstallation
1. Do [`/function ldl:_uninstall`](https://github.com/fixyldev/LastDeathLocation/wiki/Functions---Uninstall) to properly delete all references of the datapack in your world.
2. Do `/datapack disable <datapack>`.
3. Locate your world folder.
4. Open the `datapacks` folder.
5. Delete the zip archive.
