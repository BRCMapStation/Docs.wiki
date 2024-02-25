# Stage Chunk
![image](https://github.com/BRCMapStation/Docs/assets/42678262/c00ea807-2153-48a2-8d53-bb80a88192d2)

## What does it do?
The primary purpose of a stage chunk is optimization, stage chunks are only active when the game camera is inside of their volume. Use them to disable and hide elements that are too far away from the camera, in order to save on resources.

Some things, like [Junk](https://github.com/BRCMapStation/Docs/wiki/Junk), **MUST** be inside if a stage chunk to work properly. Otherwise the game will crash.

## Configuration
By default, the chunk created from the `GameObject/BRC MapStation/Stage` Chunk menu has a single Box Collider. This is the volume of the chunk.

It's recommended that you change the size of the chunk using the Size parameters in the Box Collider component rather than modifying the Scale in the Transform, to avoid resizing map elements that may be inside of the chunk.

![image](https://github.com/BRCMapStation/Docs/assets/42678262/20a66009-c365-43b3-a336-b837ba040f33)

You can also add multiple Box Collider triggers as children of the Chunk in order to further modify the shape of the volume. Keep in mind the layer for all these colliders must be set to `TriggerDetectPlayer`.