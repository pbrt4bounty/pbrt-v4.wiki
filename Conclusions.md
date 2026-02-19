### Summary and first conclusions

My first sensations after the experience with this scene.

The results confirm that, although the addon is not yet finished, it allows us to easily handle complex scenes in Blender.
With just a few steps, we get renders of acceptable [quality](https://github.com/pbrt4bounty/pbrt-v4/wiki/images/gallery/Moore_Lane_4004_RearYardExterior.png)
 - all geometry is exported correctly, without any problems.
 - the lights only need adjustments in some very specific cases.
 - materials are converted from Blender nodes, with a few clicks.

During this process, some small bugs have been fixed and other new features have been added.
 - Added an option to hide the geometry of area lights
 - Fixed a bug in the orientation of circular area lights.
 - Added the option to select a predefined configuration (stdIllum) in the types of lights that support it.
 - Added a filter to the 'Clone Materials' tool to decide if creates a `Coated Diffuse` shader instead of `Diffuse` in some specific cases

