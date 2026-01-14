### First steps

After opening Blender with an empty scene and importing the "MooreLane_ASWF_0623.usda" file, these are the first results:
  - The materials have not yet been adapted for Pbrt so a diffuse shader is applied with the color defined in the interface.
  - Blender lights require some adjustments but even so, they already give us a pretty optimal result.
  - Render settings are:
    - GPU Volume Path Integrator
    - 128 pixel samples

Using a feature of the plug-in, a render has been generated from each of the cameras in the scene.
The plug-in separate the geometry objects from others scene items so, geometry are only exported the first time.

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_01_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_01_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_02_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_02_0001.png) |
| :--- | :--- |
|      |      |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_03_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_03_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningToKitchen_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningToKitchen_0001.png) |
|      |      |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_droneFront_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_droneFront_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_entryNumbers_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_entryNumbers_0001.png) |
|      |      |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_entryToKitchen_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_entryToKitchen_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_exteriorDrive_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_exteriorDrive_0001.png) |

(Work in progress..)