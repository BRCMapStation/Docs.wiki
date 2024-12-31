# Navigation Mesh
![image](https://github.com/user-attachments/assets/2ec7987f-1524-4ef7-9851-21e2ff9a2b81)

## Overview

The navigation mesh manager quickly sets up the navigation info required for police to get around your map.

The yellow box around your map outlines the area that helicopters are allowed to fly around, and should mostly enclose your map. You can adjust the box by editing the values in the inspector, or disable Automatic Helicopter Pathing completely if you know how Unity navigation works and you wish to do it manually.

Most of the time, leaving the values as-is and clicking "Generate Navigation Meshes" and then "Align Helicopter Spawns" will generate proper navigation for your map. You can check the meshes by clicking on them in the hierarchy:

![image](https://github.com/user-attachments/assets/cd69b9cf-26a1-4a5a-aef7-3fc40e8b12c8)

The big floating one is the generated helicopter navigation mesh. Here you can see which areas the AI will be able to traverse.

## Helicopter Spawns

Make sure the transform handles for your helicopter spawns are placed flush on the nav mesh for the helicopter:

![image](https://github.com/user-attachments/assets/26d1ae6c-aaa7-4ed5-931f-276c92c2ac3e)

The spawner mesh represents where the helicopter will fly in from, towards the transform handles. This doesn't have to be flush with the nav mesh:

![image](https://github.com/user-attachments/assets/e57b39b9-9ab4-4f47-a8bc-5586dd12791a)

Clicking the "Align Helicopter Spawns" button in the Nav Mesh Manager will move copter spawners down to be flush with the nav mesh automatically.
