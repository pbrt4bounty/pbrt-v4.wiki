### First steps

After opening Blender with an empty scene and importing the "MooreLane_ASWF_0623.usda" file, these are the first issues:
  - The materials have not yet been adapted for Pbrt so a diffuse shader is applied with the color defined in the interface.
  - Blender lights require some adjustments but even so, they already give us a pretty optimal result.
  - The geometry of the area lights are always visible in Pbrt, but not in Blender. This means that when they are visible to the camera, they appear in the scene, blocking some objects

Using a feature of the plug-in, a render has been generated from each of the cameras in the scene.
The plug-in separate the geometry objects from others scene items so, geometry are only exported the first time.

Render settings are, GPU Volume Path Integrator with 128 pixel samples

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_01_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_01_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_02_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_02_0001.png) |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| In the upper left corner, the area light geometry is visible<br> in the render so, we need to set 'Is Visible' value to false |                                                              |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_03_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_03_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningToKitchen_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningToKitchen_0001.png) |
| Same light issue to solve with the 'Is Visible' option | Same light issue to solve with the 'Is Visible' option |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_droneFront_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_droneFront_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_entryNumbers_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_entryNumbers_0001.png) |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_entryToKitchen_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_entryToKitchen_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_exteriorDrive_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_exteriorDrive_0001.png) |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_kitchenCounter_01_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_kitchenCounter_01_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_kitchenCounterBook_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_kitchenCounterBook_0001.png) |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_kitchenHerbGarden_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_kitchenHerbGarden_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_livingRoom_01_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_livingRoom_01_0001.png) |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_livingRoomFireplace_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_livingRoomFireplace_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_outFromZenGarden_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_outFromZenGarden_0001.png) |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_rearYard_fromWoods_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_rearYard_fromWoods_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_rearYardCenter_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_rearYardCenter_0001.png) |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_rearYardExterior_01_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_rearYardExterior_01_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_studioExterior_01_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_studioExterior_01_0001.png) |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_studioWorkspace_01_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_studioWorkspace_01_0001.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_studioZenGarden_0001.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_studioZenGarden_0001.png) |


### Solving issues

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_diningRoom_01_0001_fix.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_diningRoom_01_0001_fix.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_kitchenHerbGarden_0001_fix.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_kitchenHerbGarden_0001_fix.png) |
| :----------------------------------------------------------- | ------------------------------------------------------------ |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_entryToKitchen_0001_fix.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_entryToKitchen_0001_fix.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/cam_studioZenGarden_0001_fix.png" width="400"/>](../wiki/images/challenges/4004moorelane/cam_studioZenGarden_0001_fix.png) |
| One of the first issues fixed is the visibility of the<br/> area's light geometry which affects multiple renders. |                                                              |


Another problem related to lights is that in this scene, Blender imports sunlight with a value of 1200000, which is a bit outside the standard values ​​for this type of light in pbrt, where values ​​above 10 produce saturated renders. To solve this, we will have to set this value to 1.0 or 1.2 at most.

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/sun_1.2_millions.png" width="400"/>](../wiki/images/challenges/4004moorelane/sun_1.2_millions.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/sun_1.0.png" width="400"/>](../wiki/images/challenges/4004moorelane/sun_1.0.png) |
|:----|:----|
| Original Sun value: 1200000.0 | Sun value set as 1.0 |


### Recap

The first impression is that the results, both in geometry and lights in general, are quite good, with few errors, easy to solve. Partly thanks to Blender's USD importer, which does a great job, and also, the efficiency of the Pbrt4blender plugin.

Some statistics:
  - the export time to .pbrt format is 94 seconds
  - the size of the generated files is around 2 Gb
  - of the total files:
    - the size of the generated .pbrt files, with lights, camera and materials is around 58 Mb
    - the rest are binary .ply files with the geometry
  - render time: 2 minutes, 45 seconds
    - 2 minutes 39 seconds to import the files to pbrt
    - 6 seconds of render time, for 1440 x 810, 128 samples per pixel

[Going to Materials now..](https://github.com/pbrt4bounty/pbrt-v4/wiki/4004-Moore-Lane-materials)
