#### First steps

The process of converting this scene into something that Pbrt can render, poses some interesting challenges for the implementation and design of the plugin. Blender itself needs more than 8GB to load and display the scene, even heavily using the 'hide in viewport' option.

[<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/jungleruins/JungleRuins_0.png"/>](../wiki/images/challenges/jungleruins/JungleRuins_0.png)

After solving some problems with the project structure, we made the first render, still without translated materials.
Here are some numbers after the first few steps:
  - the geometry description file had a size of 1.8 GB
  - the total number of lines of text in that file was 43 million (yes, millions...)
  - to get an idea of the number of instances:
    - each instance needs 4 lines of text: AttributeBegin, Transform, ObjecInstance and AttributeEnd
    - that means the scene contains around 4 million instances

[<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/jungleruins/first_render_no_mats_0.png"/>](../wiki/images/challenges/jungleruins/first_render_no_mats_0.png)

(WIP...)