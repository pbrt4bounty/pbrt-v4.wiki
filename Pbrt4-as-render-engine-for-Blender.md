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
  - [x] Coated Diffuse.
  - [x] [Conductor](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#conductor)
  - [x] [Coated Conductor](https://github.com/pbrt4bounty/pbrt-v4/wiki/Shaders#coated-conductor)
  - [x] Subsurface.
  - [x] Dielectric.
  - [x] Thin Dielectric.
  - [x] Hair.
  - [x] Measured.
  - [x] Mix.
  - [x] Diffuse Transmission.
  - [x] Cook Torrance(Added by Intel OpenPGL implementation..).

### Textures:

  - [x] Image
  - [x] Marble
  - [x] Dots(color & float)
  - [x] Wrinkled
  - [x] Windy
  - [x] Fbm
  - [x] Mix(color & float)
  - [x] Checkerboard(color & float)
  - [x] Bilerp(color & float)

### Lights:
Blender native light types supported. Some ones are translated to the PBRT-v4 types

  - [x] Point
  - [x] Sun (as Constant or Textured)
  - [x] Spot
  - [x] Area ( all shapes with the ability to use an image file)

### Cameras

  - [x] Perspective
  - [x] Orthographic
  - [x] Realistic
  - [x] Spherical

### Volumes

  - [x] Cloud Grid
  - [x] NanoVDB
  - [x] Uniform Grid
  - [ ] Blender native Smoke simulations( I need manage .vdb Blender cache files to .nvdb)

### General

  - [x] Multi-material per object(spliting geometry per-material index)
  - [x] Texture 'alpha' ( like as 'sprite' concept.)
  - [x] MotionBlur
  - [x] Animation
  - [x] Material Preview( even Hair shape type)
  - [x] PlyMesh Displacement(with texture)

### Others

  - [ ] Manage to compile using LLVM & Clang 14 under Windows 10 (not GPU..)
  - [ ] Build as .dll to embed into other applications.
  - [ ] Create a c++ API(low priority..)

