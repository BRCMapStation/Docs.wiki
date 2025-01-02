# Map Options

![image](https://github.com/user-attachments/assets/135a1fb6-3141-4508-b855-e9b39cc0ef39)
![image](https://github.com/user-attachments/assets/c9414ec7-ac24-4b96-9fe4-da5f7ab1389e)

## Overview
Map options allow you to add some customization to your maps by letting the user choose between custom defined options specific to them.

## How to use
First create a Map Options object by heading to GameObject -> BRC MapStation -> Map Options. There should only be 1 of this component per map.

You'll be presented with a blank Map Options component. Click the "Add" button to add your first option.

![image](https://github.com/user-attachments/assets/6727c888-1e99-4289-9607-afe05b3cfcd6)

The "Name" field should be unique to each option.

By default, the possible values will be OFF and ON, but you can remove/rename/add new ones as you wish. Make sure you also pick the value you want to be the default using the "Default value" dropdown.

![image](https://github.com/user-attachments/assets/4f7d2acd-7c7f-4cd5-b2fd-a7a4f2c02b1d)

The "Description" and "Preview Camera" fields are optional. These will be displayed in-game when the player is changing map options if they're set.

If you want to create a Preview Camera, create a new Camera in your scene and give it the "Camera Registerer" component.

![image](https://github.com/user-attachments/assets/ba9613d5-dcbd-4dca-9a80-888511ed3c7b)

Make sure the GameObject for the preview camera is not set to active, then assign it to your Map Option.

![image](https://github.com/user-attachments/assets/a886df34-638a-498c-a685-07d30381c064)

In-game, you should now have a "Map Options" app in your phone.

![image](https://github.com/user-attachments/assets/c2944ab6-42db-4a69-bfac-c5af904c384c)

## Toggling GameObjects

To make a GameObject activate/deactivate depending on map options, add an "Active On Map Option" component to it.

![image](https://github.com/user-attachments/assets/c2e4d4ba-17a3-45d9-82c6-9cdc694c54e0)

Pick your desired option using the Option dropdown, and then add the Values you want to make the GameObject activate using the "Add" button under "Values"

The following will make the GameObject active when the "Quality" map option is set to either "Medium" or "High"

![image](https://github.com/user-attachments/assets/0b9df93a-520c-47b3-b069-f5e12e031f53)

You can set the Filter Mode to "Option Doesnt Match Any Value" to invert the condition, so the GameObject will only be active when the map option is NOT "Medium" or "High"

![image](https://github.com/user-attachments/assets/ef909607-b674-4a97-89db-b41e21062962)

## Toggling Skyboxes

To switch skyboxes using map options, create a GameObject with a "Skybox Switcher" and "Active On Map Option" components, configured as you wish.

![image](https://github.com/user-attachments/assets/9fb87834-a9af-4da4-816a-7ccaef2d76fa)
