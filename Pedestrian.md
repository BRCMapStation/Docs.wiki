# Pedestrian
![image](https://github.com/user-attachments/assets/4dc83692-aa38-4a45-a6d3-ec9c9b919cb8)

## What does it do?
Pedestrians can be made to walk around or simply stand around.

Their animations can be changed in the inspector.

![image](https://github.com/user-attachments/assets/b3a15158-a5d5-497b-b4a3-b85840b4c17a)

Note: "Report Jostle as Crime" is a cut feature - it doesn't do anything.

Streetlife ID dictates the voice the pedestrian has. MapStation includes numerous pedestrian prefabs with their IDs already set.

## Walking
You can make a pedestrian walk by adding a "Move Along Paths" component to it:

![image](https://github.com/user-attachments/assets/78e5456b-eb6b-4048-a278-db0e8d3ddb53)

The default speed values are good enough, but feel free to play around with them.

The path GameObject is just a collection of empty GameObjects that the pedestrian will traverse in a loop, in order.

![image](https://github.com/user-attachments/assets/7b1747ce-9606-4838-983f-3f9f74016727)

You can find a Pedestrian already set-up to walk around under the "GameObject/BRC MapStation/Street Life/Pedestrians/Walking" menu.

![image](https://github.com/user-attachments/assets/5c689455-ca76-4e81-a92d-58395fd90bdb)

## Considerations
Pedestrians **MUST** be placed inside of a [Street Life Cluster](https://github.com/BRCMapStation/Docs/wiki/Street-Life-Cluster), otherwise they won't function.