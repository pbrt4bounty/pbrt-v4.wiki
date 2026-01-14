### First steps

After opening Blender with an empty scene and importing the "MooreLane_ASWF_0623.usda" file, these are the first issues:
  - The materials have not yet been adapted for Pbrt so a diffuse shader is applied with the color defined in the interface.
  - Blender lights require some adjustments but even so, they already give us a pretty optimal result.
  - The DoF value for the cameras is 8.0 and this generate a very blurry rendering result in pbrt, so we need to disable 'dof' or set it to a more low value.

Using a feature of the plug-in, a render has been generated from each of the cameras in the scene.
The plug-in separate the geometry objects from others scene items so, geometry are only exported the first time.

Render settings are, GPU Volume Path Integrator with 128 pixel samples

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_01_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_01_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_02_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_02_0001.png) |
| :--- | :--- |
| In the upper left corner, the area light geometry is visible<br> in the render so, we need to fix |      |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_03_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_03_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningToKitchen_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningToKitchen_0001.png) |
|      |      |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_droneFront_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_droneFront_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_entryNumbers_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_entryNumbers_0001.png) |
|      |      |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_entryToKitchen_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_entryToKitchen_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_exteriorDrive_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_exteriorDrive_0001.png) |
| | For the leaves, the scene uses a simple textured plane.<br> This will be fixed when we set up an alpha texture |

(Work in progress..)