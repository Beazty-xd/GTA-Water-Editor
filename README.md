# GTA Water Editor

A visual editor for the GTA V `water.xml` file. Add, move, cut and merge water on the real map, then export it for FiveM.

It is one HTML file. There is nothing to install and it works offline.

![GTA Water Editor](images/editor.png)

## Contents

- [Features](#features)
- [Start](#start)
- [Add the water to your FiveM server](#add-the-water-to-your-fivem-server)
- [Do I need client.lua?](#do-i-need-clientlua)
- [How to use the tool](#how-to-use-the-tool)
- [What the settings mean](#what-the-settings-mean)
- [Keyboard and mouse](#keyboard-and-mouse)
- [Problems and answers](#problems-and-answers)
- [Limits](#limits)
- [Credits](#credits)

## Features

- See all GTA V water on the map: water, calming areas and wave areas
- Draw, move, resize and delete water
- **Cut hole:** remove only the water inside a box. The water around it stays
- **Merge file:** join the water of two maps into one file
- **Go to:** paste a `vector3` from the game and jump there
- **Snap:** edges stick together, so there are no gaps
- **Error check:** finds gaps, water on top of water and wrong values
- Copy, paste, undo and redo
- Export a `water.xml` or a ready FiveM resource

## Start

1. Download `GTA_Water_Editor.html`.
2. Open it in Chrome or Edge.
3. The original GTA V water is already loaded. To edit your own file, click **Open water.xml** or drop the file on the page.
4. Make your changes.
5. Click **Export FiveM resource** or **Export XML**.

Keep a backup of your own `water.xml` before you replace it.

## Add the water to your FiveM server

> [!IMPORTANT]
> There are two ways. **Use only one of them.**
>
> | | Way 1: client script | Way 2: replace the original water |
> |---|---|---|
> | Needs `client.lua` | **Yes** | **No** |
> | Needs `gta5.meta` | No | **Yes** |
> | Good for | Most servers, and maps you share | Servers that already use their own `gta5.meta` |
> | Start and stop without a server restart | Yes | No |

### Way 1: with the client script (recommended)

1. Click **Export FiveM resource** and choose a folder name, for example `my_water`.
2. Unzip it into your server's `resources` folder.
3. Add this to `server.cfg`:

   ```cfg
   ensure my_water
   ```

4. Restart the server.

The folder looks like this:

```text
my_water/
├── fxmanifest.lua
├── client.lua
└── water.xml
```

**To put the water inside your own map resource**, copy `client.lua` and `water.xml` into it and add these lines to its `fxmanifest.lua`:

```lua
file 'water.xml'
client_script 'client.lua'
```

If the map already has its own `client.lua`, rename this one first, for example to `water_client.lua`.

### Way 2: replace the original water (no client script)

> [!IMPORTANT]
> **With this way you do NOT need `client.lua`.** The game loads your `water.xml` in place of the original one.

1. Click **Export XML** to get your `water.xml`.
2. Open OpenIV, go to `common.rpf/data/levels/gta5/` and copy `gta5.meta` out of the game.
3. Open `gta5.meta` in a text editor and search for `water.xml`. Change only the path, so it points to your resource:

   ```text
   resources:/my_water/water.xml
   ```

   `my_water` must be the exact name of your resource folder. Leave the `WATER_FILE` type next to it as it is.

4. Put these three files in the folder:

   ```text
   my_water/
   ├── fxmanifest.lua
   ├── gta5.meta
   └── water.xml
   ```

5. Use this `fxmanifest.lua`:

   ```lua
   fx_version 'cerulean'
   game 'gta5'

   replace_level_meta 'gta5'

   files {
       'gta5.meta',
       'water.xml'
   }
   ```

6. Add `ensure my_water` to `server.cfg`, restart the server and join again.

> [!WARNING]
> Only one resource can replace `gta5.meta`. If another resource on your server already has `replace_level_meta`, do not add a second one. Change the water path in the `gta5.meta` you already have.

**Already have a resource that loads a custom `water.xml`?** Then you only need to swap the `water.xml` file inside it. You need nothing else from this tool.

## Do I need client.lua?

> [!NOTE]
> **Way 1: yes. Way 2: no.**

The original `water.xml` is inside each player's own game files, not on your server. If you only put a new `water.xml` in a server folder, nothing happens. Something has to tell the game to use it.

In Way 1, `client.lua` does that:

- When a player joins, it loads your `water.xml` with `LoadWaterFromPath`.
- When the resource stops, it puts the original GTA water back with `ResetWater`.
- If the file cannot be loaded, it prints a red message in the F8 console.

It runs once and then does nothing, so it does not slow the server down.

In Way 2, `gta5.meta` does this job, so the script is not needed.

## How to use the tool

### Remove water under your map

![Cut hole](images/cut-hole.png)

1. Click **Cut hole** or press `C`.
2. Draw a box over your map.

Only the water inside the box is removed. You can also type exact numbers on the right. Use **Only at height** to cut one water level and keep the others.

### Add a pool or a lake

1. Press `1` and draw a box.
2. Set **Height (z)** on the right. This is the height of the water surface in the game.
3. To make it calm, press `2` and draw a calming area over it.

### Join the water of two maps

The game can use only one `water.xml` at a time. If two maps bring their own, one of them loses its water.

1. Open the `water.xml` of the first map.
2. Click **Merge file** and choose the `water.xml` of the second map.
3. The tool shows what will change and where the two maps clash.
4. Export the new file and use only that one on your server.

### Check for errors

![Error check](images/check.png)

Open the **Check** tab. Click a problem to go to it. Only your changes are checked, not the original GTA water.

## What the settings mean

**Water** is the water surface.

| Setting | Meaning |
|---|---|
| minX, maxX, minY, maxY | The four sides of the piece |
| Height (z) | Height of the water surface. The sea is 0, the Alamo Sea is 30 |
| Shape | A box, or a triangle in one of four directions |
| Opacity | How strong the water looks in each corner, 0 to 255. Most GTA water uses 26 |
| Invisible, Limited depth, No stencil | Extra game options. All of the original water has them off |

**Calming** makes waves smaller in an area. A lower number makes flatter water. The Alamo Sea mostly uses 0.05.

**Wave** sets the wave size and direction in an area. Direction goes from -1 to 1: X 1 is east and Y 1 is north.

## Keyboard and mouse

| Key | Action |
|---|---|
| `S` | Select |
| `M` | Select many. Draw a box around the pieces |
| `1` `2` `3` | Draw water, calming, wave |
| `C` | Cut hole |
| `Ctrl+C` `Ctrl+V` | Copy, and paste at the mouse |
| `Ctrl+Z` `Ctrl+Y` | Undo, redo |
| `Ctrl+A` | Select all on the visible layers |
| `Ctrl+S` | Export XML |
| Arrow keys | Move the selection by 2 m, or 20 m with `Shift` |
| `Delete` | Delete the selection |
| `Esc` | Cancel |
| Mouse wheel | Zoom |
| Drag an empty spot, `Alt`+drag or middle button | Move the view |
| Right click | Copy the position |

Click the same spot again to reach the piece below. `Shift`+click adds or removes one piece.

## Problems and answers

**The waves are bigger than in the normal game.**
Some older water editors come with changed wave sizes. A `water.xml` made with one of them has bigger waves everywhere. Start again from the water built into this tool, or lower the wave size in your file.

**The water did not change in the game.**
Press F8 and look for a red message. Check that the resource is started and that no other resource changes the water.

**Two maps with custom water do not work together.**
Merge their files and run only one water resource.

**Some rivers have no boxes in the tool.**
Rivers that run downhill, such as Raton Canyon, are 3D models in the game's map files. They are not in `water.xml`, so this tool cannot change them.

**I want water on a slope or in a circle.**
`water.xml` only has flat boxes and triangles that follow the map's X and Y. Build a round lake from several small pieces.

## Limits

- By default the game's water area goes from X -4000 to 4500 and Y -4000 to 8000. Water outside it may not show correctly.
- The map picture can be about 20 to 30 m off. For exact work, use coordinates from the game.
- Positions are saved in whole metres.

## Credits

Built by **B3AZTY X3**.

Based on the idea and controls of an earlier community `water.xml` editor by an unknown author. If it is yours, open an issue and you will be credited.

This is a fan-made tool. It is not made or approved by Rockstar Games, Take-Two or Cfx.re. The GTA V map picture and original water data belong to Rockstar Games.
