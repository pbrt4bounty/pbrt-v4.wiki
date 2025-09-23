## Blender implementation, current state.

### Why an integration in Blender..??

Because Blender is a great free and open-source project. The purpose of this integration is to make it easier to create scenes, define materials, and render them easily with pbrt. Although there is no defined roadmap, this is a list of the things I would like to implement and their current status.
I follow Blender development closely, so this integration is compatible with the latest version of Blender and also nightly builds.

### Geometry:

Geometric objects are exported in the compact and efficient binary PLY format.

  - [x] Meshes.
  - [x] Mesh Lights.
  - [x] Extruded Curves ( as polygon mesh..).
  - [x] MetaBalls ( as polygon mesh..).
  - [x] Instances.
  - [x] Proxys ( as instances..).
  - [x] Particle systems( as instantiated objects).
  - [x] Binary hair files directly to pbrt(Cem Yuksel .hair format).
  - [x] Native Blender hair to .pbrt format to use in GPU mode or also to binary .hair to use with CPU mode.
  - [x] Point Clouds (as instantiated object. w.i.p).
  - [ ] Blender geometry nodes.

### Materials:

All PBRT materials are currently supported.

Translate and implementing the pbrt materials using nodes is not a easy task. But anyway is work in progress..

  - [x] Conductor.
  - [x] Coatted Conductor.
  - [x] Diffuse.
  - [x] Coated Diffuse.
  - [x] Subsurface.
  - [x] Dielectric.
  - [x] ThinDielectric.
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

