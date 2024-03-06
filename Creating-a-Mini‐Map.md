# Creating a Mini-Map

This tutorial explains how to create a simple Mini-Map for your map.

It assumes you've already created and worked on a Map.

## Setting up a blank Mini-Map

If you're working on a map made on MapStation version `0.14.0` or newer, you should have a basic Mini-Map setup in your map folder, consisting of a `MiniMap.prefab` asset and a `MiniMapMaterial.mat` asset:

![image](https://github.com/BRCMapStation/Docs/assets/42678262/7b7c6638-e9c2-4bf6-af38-c8a01b3f36d8)

If you don't have these files, right click anywhere in your Map's directory in the Project Explorer and click on `Create -> BRC MapStation -> MiniMap`

![image](https://github.com/BRCMapStation/Docs/assets/42678262/fc94a716-1588-4786-b545-cd66e5c5a01e)

This will create the two missing resources.

## Editing the Mini-Map

An easy way to edit your Mini-Map is by opening the Scene for your map, then at the top of your screen clicking on `BRC MapStation -> Edit MiniMap`

![image](https://github.com/BRCMapStation/Docs/assets/42678262/89c8a936-1a37-46b0-9a11-c788cc29237c)

This will open the Mini-Map prefab in edit mode.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/8250d378-5ee5-4f38-9ca3-0a56398c95d5)

From here, it's recommended you switch the "Context" from "Hidden" to either "Gray" or "Normal", in order to be able to see your Map as you work on the Mini-Map.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/a8586c72-1bf7-447e-8442-d873164426eb)

A fast way to prototype or build a Mini-Map is using Probuilder. I will start with a Plane and will extrude all around my map geometry.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/b652662e-8fdf-4a18-a408-0fae0688d1d4)

Probuilder is a very complex tool and very much out of scope for this tutorial, so I won't get into detail. Using Probuilder, I've built a rough representation of the skateable areas in my map:

![image](https://github.com/BRCMapStation/Docs/assets/42678262/97340914-a936-4d0a-bb6e-af4eeb035f6e)

We can now drag the MiniMapMaterial to our Mini-Map meshes and adjust it to our liking:

![image](https://github.com/BRCMapStation/Docs/assets/42678262/a82222b3-8ebe-450f-8621-0abd66e12437)

The important values to edit are "Height Low" and "Height High". These define the range of the gradient.

For my map, I felt that a "Height High" of 0 and a "Height Low" of -30 worked well and gave the map a nice gradient:

![image](https://github.com/BRCMapStation/Docs/assets/42678262/cbbb3471-ae1b-45ae-831b-f2362e3961cc)

We're done! With the blockout and material set up, you can now leave the Prefab editor and build the map!

## Testing

Going in-game and taking the phone out we can see the Mini-Map works perfect and pretty accurately represents the map geometry:

![image](https://github.com/BRCMapStation/Docs/assets/42678262/9a2a26da-0bc1-49cf-88a6-8e863dc23bc5)

Also on the pause menu:

![image](https://github.com/BRCMapStation/Docs/assets/42678262/e1904de5-aef1-44be-9ee4-a56bf8acc7a5)

