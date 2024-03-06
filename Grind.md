# Grinds

![image](https://github.com/BRCMapStation/Docs/assets/133804051/b82e9f9f-d9b2-4972-8068-a5e778787a46)

## What Does It Do?

The Grinds feature adds a Grind Prefab into your scene. The grind system works independently from models, with their own visualizer and collision system.
This prefab has 2 important elements, the nodes and the line.

Nodes are the black stars in the grind prefab, while the lines are the red bars between the nodes
You can move these black stars as you want to create your grind paths.

![image](https://github.com/BRCMapStation/Docs/assets/133804051/5aa02aee-b48e-4121-95f8-ed96a4fde56c)
![image](https://github.com/BRCMapStation/Docs/assets/133804051/8cb0f0ff-6cc4-485d-9f16-0621bb67d7dc)


In game, on contact with a line, the player will start grinding alongside the lines.

![image](https://github.com/BRCMapStation/Docs/assets/133804051/a4d53871-ff25-430d-b07b-d5aac59af17d)

## Common Problems

You might run into a problem where some grinds might break your combo when you jump out of them.

The easiest way to fix this is by selecting the "GrindPath" child GameObject in your grind and checking "Prevent Combo Breaking" in the inspector.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/17ed7d68-7afb-44e8-8289-bc2553cba6e3)

![image](https://github.com/BRCMapStation/Docs/assets/42678262/d15aabd7-a01d-4bf6-afbf-fa340eca40a6)

This adds a very small buffer to when you can land on the floor after jumping out of a grind, making it so that you don't land on the surface below the grind immediately when you jump.

Other ways to fix it are by elevating the grind rail above the surface below, or applying the "NonStableSurface" layer to the surface below, making it so that you slide off it instead of landing on it.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/671a5402-3c49-47dc-b3ff-92e482b92fa0)


## Longer and turning Grinds

In this example, you wish to make the grind on this green railing longer, and expand it to the gray railing.

What you need to do here is to click on the node you wish to expand from, then press C your keyboard, this will create a new node that you can move to your desired spot, here it will be on the gray railing

![tutoto](https://github.com/BRCMapStation/Docs/assets/133804051/e658e0b5-0a18-4e5c-ad84-bb5a9c9b3003)

![image](https://github.com/BRCMapStation/Docs/assets/133804051/fde4134d-9bfc-447e-9a3a-fac96ecb290a)

_Notice how the new node is named 3, and how a second line was created. Names of nodes and lines do not matter, but they are named in a numbered ordered for clarification._

You can also add a new node by clicking on the node you want to expand, then clicking "Add Node" on the Inspector

![image](https://github.com/BRCMapStation/Docs/assets/133804051/cd0e6089-fafe-4ac7-8a72-7597047bc476)

# Features

**Almost every element in a grind prefab has it's own configuration options, everything that is in a red square in this image has options that you can modify to your will**

![image](https://github.com/BRCMapStation/Docs/assets/133804051/d81f4697-d553-469c-8517-57235a382e7e)

## Grind Prefab Options

By Clicking on the grind prefab, you can repair a grind that the tools consider broken, you can add a new node, this node like the other examples will follow the naming convention, and you can remove a node, wich will remove the last node in order in the current grind prefab.

![image](https://github.com/BRCMapStation/Docs/assets/133804051/29b2346f-7644-4f25-9741-1fb1b3eee235)

## Nodes Options

### Retour / Turn around

On a node, checking the Retour / Turn around checkbox will make that node a Retour, your character on contact with that node will turn around and grind on the opposite direction

![fgsfg](https://github.com/BRCMapStation/Docs/assets/133804051/55f9e706-fe99-488d-a6e6-b64269cf586b)

### Node orientation

If you need to orient nodes to be upright or upside down, you can click on a node and click on one of the 2 buttons in the inspector

![image](https://github.com/BRCMapStation/Docs/assets/133804051/a2961ada-fe95-4ff5-b3e1-136109945eca)

## Lines Options

### Poles

Checking the "Is Pole" checkbox will turn the current end of the line into a pole.
When the player reaches the end of a grind and it's a pole, they handplant.

> :warning: **WARNING**: This *also* happens when going *down* a pole: the player handplants inside the pole. Avoid this by adding an extra non-pole line at the bottom.

![pole](https://github.com/BRCMapStation/Docs/assets/133804051/abfb1fa1-0ab2-46a3-953a-c0a9e05d7370)


### Corner Boosts

You can remove the corner boost from lines in a grind by unchecking the checkbox in Corner Boost, the Corner boost checkpoint is enabled by default.

Disabling a corner boost on a line will make the player impossible to get a corner boost when turning from that specific line.

![cornerboost](https://github.com/BRCMapStation/Docs/assets/133804051/3502d8b1-b03e-47e6-bf84-4264de072319)

### Upward Grind Jump

Jumping from a grind that is angled up will give you more height, uncheck the checkbox to disable it.

### Always Flip Back

At the end of a grind, this makes your character do a 180 degree flip, uncheck the checkbox to disable it

### Sound Effects

Lets you pick between a variety of sound effects for your grind line.

### Split Line

The Split line button will split a line in 2, by adding a new node in the middle.

![image](https://github.com/BRCMapStation/Docs/assets/133804051/326e38da-d84d-41d3-a5b4-b3babbb800ff)

### Join Nodes, make loops

Select two nodes at once and click "Join Nodes" to join them with a line. This can be used to make loops, among other things.