

## What does it do?
Allows you to add custom meshes for pedestrians.

![image](https://github.com/user-attachments/assets/d5420b01-8257-4610-b324-dcf43767ee58)

_Custom NPC in action_

# Setup
## Blender
You can find a Pedestrian Base **.blend** [here](https://github.com/BRCMapStation/MapStation/raw/main/Misc/Custom%20Ped%20Base.blend) to help setup your pedestrian.

**NOTE!** You will need the [A-Ribeiro FBX Exporter](https://github.com/A-Ribeiro/CustomBlenderFBXExporter) Blender add-on to export your FBX correctly.
You can then import your mesh in Blender, parent it to the Armature and export as FBX (A-Ribeiro) using those settings.

Make sure to select the "RemoveGhost" option under the exporter settings (locations can vary per version).

![image](https://github.com/user-attachments/assets/e7816601-cb53-41b0-9578-9988348647f7)
![image](https://github.com/user-attachments/assets/2c4c9aa6-735d-40c9-b056-997e96c4765e)

![settings2](https://github.com/user-attachments/assets/5d6e740b-f764-4986-8427-7005c87453b6)
![settings3](https://github.com/user-attachments/assets/4ce07fb7-0888-4f7e-b325-f7d1379e0027)

## Unity
Import your FBX, set its rig to humanoid then drag it in a **Pedestrian Empty** (you can use one from the [MapStation Pedestrians](https://github.com/BRCMapStation/Docs/wiki/Pedestrian) and replace the Character Prefab with your own .FBX).

![hierarchy](https://github.com/user-attachments/assets/086f8e3e-3675-41aa-8078-a7c208f7ab7d)

Copy and paste each component from the MapStation Pedestrian Prefab onto your FBX.

![components](https://github.com/user-attachments/assets/c7866570-c8b8-436a-8c73-51716558bc3c)
![image](https://github.com/user-attachments/assets/05b8e241-25a0-4863-8ac4-2dd155d755fa)

**Make sure to replace the Audio Source and Animator components in the Vanilla Asset Reference Script with your FBX's components. You can do so by dragging the component in the elements as seen below.**

![image](https://github.com/user-attachments/assets/361ce94c-d4ac-4e72-89c4-f8ee82a4d9f4)
![image](https://github.com/user-attachments/assets/371b26b4-249b-40f2-87ba-55a0baa56ddf)

Change the **layer** of your FBX to **StreetLife** and assign to childrens of your parent.

![image](https://github.com/user-attachments/assets/379d5c35-c520-4444-b8b3-5afc369321bf)
![image](https://github.com/user-attachments/assets/e934af64-3072-4f32-9852-5e4774050c8c)

You can also change your LOD renderer under the **LOD Group** component to your new mesh.

![image](https://github.com/user-attachments/assets/103c9eab-72b5-4a4d-92b5-c6c24b8a2dfb)

# Considerations
Refer to the [Pedestrian](https://github.com/BRCMapStation/Docs/wiki/Pedestrian) and the [Street Life Cluster](https://github.com/BRCMapStation/Docs/wiki/Street-Life-Cluster) pages for how to set up Pedestrians properly.
