## Plugin implementation, current state.

### Geometry:

Geometric objects are exported in the compacted and efficient binary PLY format.

  - [x] Meshes.
  - [x] Mesh Lights.
  - [x] Extruded Curves ( as polygon mesh..).
  - [x] Meta Balls ( as polygon mesh..).
  - [x] Instances.
  - [x] Proxy's ( as instances..).
  - [x] Particle systems( as instantiated objects).
  - [x] Binary hair files directly to pbrt(Cem Yuksel .hair format).
  - [x] Native Blender hair to .pbrt format to use in GPU mode or also to binary .hair to use with CPU mode.
  - [x] Point Clouds (as instantiated object. w.i.p).
  - [x] Blender geometry nodes. In some cases, we need to add a 'Realize Instances' node.

### Materials:

All PBRT materials are currently supported.

Translate and implementing the material system using nodes is not a easy task. But anyway, it's a work in progress..

  - [x] [Diffuse](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#diffuse)
  - [x] [Diffuse Transmission](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#diffuse-transmission)
  - [x] [Coated Diffuse](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#coated-diffuse)
  - [x] [Conductor](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#conductor)
  - [x] [Coated Conductor](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#coated-conductor)
  - [x] Subsurface.
  - [x] Dielectric.
  - [x] Thin Dielectric.
  - [x] Hair.
  - [x] [Measured](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#measured)
  - [x] [Mix](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#mix)
  - [x] Cook Torrance(Added by Intel OpenPGL implementation..).

### Textures:

  - [x] Image
  - [x] Marble
  - [x] Dots
  - [x] Wrinkled
  - [x] Windy
  - [x] Fbm
  - [x] Mix
  - [x] Checkerboard
  - [x] Bilerp
  - [x] Ptex
  - [x] Constant
  - [x] Scale

### Lights:
Blender native light types supported. Some ones are translated to the PBRT-v4 types

  - [x] Point
  - [x] Sun (as Constant or Textured)
  - [x] Spot
  - [x] Area (all shapes with the ability to use an image file)

### Cameras

  - [x] Perspective
  - [x] Orthographic
  - [x] Realistic
  - [x] Spherical

### Volumes

  - [x] Cloud Grid
  - [x] Nano VDB
  - [x] Uniform Grid
  - [ ] Blender native Smoke simulations( I need manage .vdb Blender cache files to .nvdb)

### General

  - [x] Multi-material per object(splitting geometry per-material index)
  - [x] Texture 'alpha' ( like as 'sprite' concept.)
  - [x] Motion Blur
  - [x] Animation
  - [x] Material Preview( even Hair shape type)
  - [x] Ply Mesh Displacement(with texture)

### Others

  - [ ] Manage to compile using LLVM & Clang 14 under Windows 10 (not GPU..)
  - [ ] Build as .dll to embed into other applications.
  - [ ] Create a c++ API(low priority..)

