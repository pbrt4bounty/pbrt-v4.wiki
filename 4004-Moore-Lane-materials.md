### Let"s talk about materials now..

The Pbrt plugin for Blender includes the ability to convert some of the standard Blender materials to the pbrt format.
Especially materials that are created by importing .usda, .gltf, .fbx or .abc files that basically use the Principled shader.
Although Blender's shading system is different from that used by Pbrt, it is possible to translate these shaders, with some fidelity.
Or at least, that's what we will try in the following steps.

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/materials/mats_reply_0.png" width="500"/>](../wiki/images/challenges/4004moorelane/materials/mats_reply_0.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/4004moorelane/materials/mats_reply_1.png" width="500"/>](../wiki/images/challenges/4004moorelane/materials/mats_reply_1.png) |
|:----|:----|
| Basic material created by Blender when importing USD's.<br> A 'Principled' node with an image texture in the diffuse port | The shader converter is packaged in a Blender Operator,<br> placed in the Material UI panel as a simple button |

(Work in progress..)