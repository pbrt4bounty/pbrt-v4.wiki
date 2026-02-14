#### First steps

The process of converting this scene into something that Pbrt can render, poses some interesting challenges for the implementation and design of the plugin. Blender itself needs more than 8GB to load and display the scene, even heavily using the 'hide in viewport' option.

[<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/jungleruins/JungleRuins_0.png"/>](../wiki/images/challenges/jungleruins/JungleRuins_0.png)

After solving some problems with the project structure, we made the first render, still without translated materials.
[<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/challenges/jungleruins/first_render_no_mats_0.png"/>](../wiki/images/challenges/jungleruins/first_render_no_mats_0.png)