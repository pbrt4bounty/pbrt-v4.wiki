### Challenges or demonstration of capabilities

Although I am aware that this is a render engine as a complement to demonstrate the implementation of the technical concepts of the book, I believe that it is also a valid render engine to get decent results. Although in the past, pbrt authors have already demonstrated the engine's ability to handle complex scenes, also, I want to demonstrate the ability of my Blender implementation to handle professional assets.

What I'm using..

Software:

  - the latest Blender 'main' branch code, daily compiled by myself(currently, 5.1 alpha).
  - the 'pbrt4blender' branch of this fork
  - my Pbrt4 for Blender plugin implementation

Scenes:

  - [ Intel 4004 Moore Lane USD package](https://dpel.aswf.io/4004-moore-lane/)

  - [ Jungle Ruins and Sponza ](https://www.intel.com/content/www/us/en/developer/topic-technology/graphics-research/samples.html)

Some other's in the radar..

[OpenPbr Shader Playground](https://dpel.aswf.io/openpbr-shader-playground/) Des-estimated for now due this [issue](https://github.com/DigitalProductionExampleLibrary/OpenPBRShaderPlayground/issues/15)

[ALab](https://dpel.aswf.io/alab/)

I want to reflect the entire process of loading the scenes into Blender and adapting the materials and lights until I get a acceptable render, using the result obtained with Cycles as a reference.

**Clarification**: this is not a comparison between the capabilities of the 2 render engines since Cycles is a professional engine, tested in several projects

### Process for '4004 Moore Lane'

[First steps](https://github.com/pbrt4bounty/pbrt-v4/wiki/4004-Moore-Lane)

  - Import the USD scene into Blender
  - Launch the first pbrt render 'as is'
  - Solve a few light issues

[Materials process](https://github.com/pbrt4bounty/pbrt-v4/wiki/4004-Moore-Lane-materials)

  - Materials convert utility
  - First render after convert materials
  - (WIP..)

