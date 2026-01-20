### Let"s talk about materials now..

The Pbrt plugin for Blender includes the ability to convert some of the standard Blender materials to the pbrt format.
Especially materials that are created by importing .usda, .gltf, .fbx or .abc files that basically use the Principled shader.
Although Blender's shading system is different from that used by Pbrt, it is possible to translate these shaders, with some fidelity.
Or at least, that's what we will try in the following steps.

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/materials/mats_reply_0.png" width="400"/>](../wiki/images/challenges/4004moorelane/sun_1.2_millions.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/materials/mats_reply_1.png" width="400"/>](../wiki/images/challenges/4004moorelane/sun_1.0.png) |
|:----|:----|
| Typical material created by Blender when importing .usda files.<br> A 'Principled' node with an image texture linked to diffuse| The shader converter is packaged in a Blender Operator, placed<br> in the Material UI panel as a simple button |

(Work in progress..)