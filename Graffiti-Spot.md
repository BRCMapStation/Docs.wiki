# Graffiti

![graffiti spots in game (used)](https://github.com/BRCMapStation/Docs/assets/26658205/6db0e27d-17f1-4daa-bcfc-a32d861ae7dd)


## What does it do

Adds a 'GraffitiSpotPrefab' in your Unity scene. You can select the size of graffiti you need under the 'Graffiti' drop menu. This allows you to place a spot where you can graffiti in game.

![graffiti spots in game](https://github.com/BRCMapStation/Docs/assets/26658205/87d0b022-e116-4d43-9850-041aed33a9fc)


## Configuration

When adding a graffiti spot, you need to generate an Uid for it, else it won't work and crash your game.

![empty Uid](https://github.com/BRCMapStation/Docs/assets/26658205/2ebbde25-0575-40ee-99c9-3791a79f0055)
![graffiti properties](https://github.com/BRCMapStation/Docs/assets/26658205/b52952bb-7a17-4ed0-b802-ec4a6a338268)

The area on which the graffiti will be displayed is previewed by a pink rectangle over your mesh, essentially being a projection.

![graffiti size variants in project](https://github.com/BRCMapStation/Docs/assets/26658205/78d467a4-f232-421b-9233-e62a97ed3604)

You might also want to uncheck the "Report As Crime" box, if you don't want players getting heat for tagging the spot.

## Projection techniques

By default, the graffiti projection is a flat plane. This means that on uneven surfaces the decal will not wrap around properly around the geometry:

![image](https://github.com/user-attachments/assets/c469d3c4-8f32-41e4-994a-15542d1e1fc0)

Notice how the cube that's protruding out of the wall goes through the projection.

This can be fixed by opening the graffiti object, and changing the "Technique" value on the Easy Decal components of the "topGraffiti" and "bottomGraffiti" objects to "Box":

![image](https://github.com/user-attachments/assets/ded1da44-d161-4f98-8c2e-fcb4d181cf62)

The graffiti should now properly wrap around any kind of geometry

![image](https://github.com/user-attachments/assets/381c2c64-aab3-4a07-a42d-883e820434ab)

## Watch out!

**YOU NEED to generate an Uid for each graffiti you add, always make sure to do it!**