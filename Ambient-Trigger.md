# Ambient Trigger
![image](https://github.com/BRCMapStation/Docs/assets/42678262/64dfecc5-7df8-4a9a-b151-81e02d3de391)

## What does it do?
The Ambient Trigger is a component. It is very similar to an [Ambient Manager](https://github.com/BRCMapStation/Docs/wiki/Ambient-Manager) in that it defines the color of lights and shadows, but in specific areas rather than the level's global environment lighting.

## Configuration
Pick the Light and Shadow colors in the inspector using the color picker.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/998049a2-6a9f-4330-a339-0f02c2dd3284)

The `Transition Duration` field specifies how long it takes for the level's lighting to change when you enter the trigger, in seconds, while the `Revert Transition Duration` field specifies how long it takes to revert back to the default level's lighting once you leave the trigger.