# Your First Map

This tutorial explains how to create a blank map, build it, load it in the game, and then iterate on changes.

It assumes you have already installed the MapStation plugin and editor by following the guide: [Starting Up](https://github.com/BRCMapStation/Docs/wiki/Starting-up)

## Create a Blank Map

Open MapStation.Editor.

In the "BRC MapStation" menu, choose "Create Map."

![image](https://github.com/BRCMapStation/Docs/assets/376504/1ca56981-a112-4681-bb37-21a2cc94bd85)

Choose your map's identifier. Map identifiers _must_ be globally unique and _should_ follow the format: author's username, a period, map's name.  All lowercase, no spaces.

In this example, supposing my username is `cspotcode` and I want to create a circus-themed map, I can name it `cspotcode.circus`.

![image](https://github.com/BRCMapStation/Docs/assets/376504/1971c89e-14cb-4143-a0b2-b271af169e6c)

The editor will create a new, blank map.  Check the "Project" panel. Your map lives in "Assets/Maps/<your map identifier>". Any additional assets -- blender meshes, sounds, textures -- should also go into this folder.

![image](https://github.com/BRCMapStation/Docs/assets/376504/69817e55-77a1-4052-9912-622c186bf239)

> :warning: NOTE: Some of these files may not appear immediately, but do not worry. The editor will create them automatically.

<table>
<tr><td><code>Scene.cspotcode.circus</code></td><td>A Unity Scene. This is where we build the map. The name *must* match this format, including our map's identifier.</td></tr>
<tr><td><code>Properties</code></td><td>Confirm your map's display name and other options.</td></tr>
<tr><td><code>README</code></td><td>Text description of your map, shown on your map's Thunderstore page.</td></tr>
<tr><td><code>CHANGELOG</code></td><td>Included when uploading to Thunderstore.</td></tr>
<tr><td><code>icon</code></td><td>The icon shown on your map's page on Thunderstore.</td></tr>
<tr><td><code>MiniMap</code></td><td>The Mini-Map prefab, shown on the phone and pause menu.</td></tr>
<tr><td><code>MiniMapMaterial</code></td><td>Gradient material for your Mini-Map.</td></tr>
</table>

Click "Properties" and set your map's display name and author. These can be different from the map's identifier and do not have formatting restrictions.

![image](https://github.com/BRCMapStation/Docs/assets/376504/b3c5d097-c60f-4828-9647-89a120a7b801)

## Build The Map

To build your map, press F5 or choose "Build Maps" from the menu. This builds *all* your maps, but Unity is smart and will only rebuild maps which have changed.

![image](https://github.com/BRCMapStation/Docs/assets/376504/76322702-fcca-4562-beff-103e3a793a43)

The first time you do this, MapStation.Editor will prompt you to choose the output directory for testing maps. If you have already run BRC with the MapStation plugin, then this path can be auto-detected. In the MapStation "Properties" window, choose "Auto-detect."

![image](https://github.com/BRCMapStation/Docs/assets/376504/13a496a2-acb3-49e0-a6b6-ff11f8dd9ac5)

Choose "Build Maps" again. This time it should succeed.

Check the console for errors.

![image](https://github.com/BRCMapStation/Docs/assets/376504/3cfc3541-6c61-4fb0-ae19-e927ba4e4fd4)

We can open the output directory in Windows Explorer and see that all of my maps have been copied.  In this example, I am creating three maps in my editor: `cspotcode.circus`, `cspotcode.demo`, and `cspotcode.sandbox`.

![image](https://github.com/BRCMapStation/Docs/assets/376504/370ee7aa-41d7-4768-bde7-abbd88af0ff4)

## Play the Map

Launch BRC. Open the MapStation phone app.

In this example, I also have a Millenium High map installed from Thunderstore. Maps I am building locally are marked with an "L."

![image](https://github.com/BRCMapStation/Docs/assets/376504/73caf72d-c27d-4dd1-9d84-5b1417c5cbc1)

Choose your new map to load it.

If everything works, you should load into a blank void.

![image](https://github.com/BRCMapStation/Docs/assets/376504/eecc617a-3720-4289-9cbe-ef12f690466d)

## Iterating

Making maps is all about changing a few things in the Editor, rebuilding, and then testing in the game. MapStation tries to make this process as fast as possible. You do not need to restart the game to test changes.

Go back to your editor and add something from the "Game Object" -> "BRC MapStation" menu. In my example, I have added a vending machine, positioned in front of the spawn point.

> ℹ️ **See also:** [Adding Mechanics](https://github.com/BRCMapStation/Docs/wiki/Adding-Mechanics)

![image](https://github.com/BRCMapStation/Docs/assets/376504/d9d6cc9f-ae04-49cb-934e-3c599475d284)

Press F5 in the editor to rebuild the map. Then switch to the game and press F5 to reload the map. The game should go to a loading screen and reload your map with your changes.

![image](https://github.com/BRCMapStation/Docs/assets/376504/34056114-b415-47dd-ab2a-5bc3393aad0e)


