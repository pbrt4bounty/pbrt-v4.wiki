#### Credits:
The scene used here is a modified version of the original 'Automotive paint shader' for Cycles in [blendswap](https://blendswap.com/blend/31555)

### Diffuse

This material models surfaces with ideal Lambertian reflection. In addition to an optional bump or<br>normal map, it takes a single parameter that describes the surface's reflectance.

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/diffuse_base.png" width="400"/>](../wiki/images/shaders/diffuse_base.png) | Example in progress.. |
| :--- | :--- |
| Small explanation text and user-cases here  | Small explanation text and user-cases here |
| `"string type" "diffuse"` <br>`"rgb reflectance" [ 0.8 0.8 0.8 ]` | Example in progress.. |

### Coated Diffuse

The coated diffuse material dispersion model due to a dielectric interface, the top layer, and a diffuse layer of base.<br>The dispersion and absorption in the middle between the interface and the base layer can also be specified.<br>This shader model is a good match for the appearance of the surface of materials such as plastic and varnished wood.

| Render example in progress | Render example in progress |
| :--- | :--- |
| Short explanation and user-cases here | Short explanation and user-cases here |
| Example shader code here | Example shader code here |


### Diffuse Transmission

This material models both diffuse reflection and transmission, taking an additional parameter to specify<br> the amount of transmission. (Note also that its default reflectance is different than that of "diffuse".)

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/transmission_base.png" width="400"/>](../wiki/images/shaders/transmission_base.png)| Example in progress.. |
| :--- | :--- |
| Short explanation text and user-cases here | Short explanation text and user-cases here |
|Shader code example: <br>`"string type" "diffusetransmission"` <br>`"float scale" [ 50.0 ]` <br>`"rgb reflectance" [ 0.0 0.0 0.0 ]` <br>`"rgb transmittance" [ 1.0 1.0 1.0 ]`||

### Conductor

This shader describes scattering from metals, where the index of refraction (eta) and the absorption coefficient (k)<br>affect the conductor's appearance. Alternatively, the average reflectance of the conductor can be specified; this<br>can be especially useful if a conductor's appearance has been described with an image texture map.

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_base.png" width="400"/>](../wiki/images/shaders/conductor_base.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_textured_roughness.png" width="400"/>](../wiki/images/shaders/conductor_textured_roughness.png) |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| The basic shader with the Index of Refraction (eta) <br>and the Absorption Coefficient (k) set as None so, <br>the appearance is defined with the Reflectance and<br>the Roughness parameters. | We can map the 'roughness' parameter with <br> any texture, such as 'Checkerboard' where, value 1.0 <br> or white color produces a completely rough surface <br> and 0.0 or black color a completely shiny surface. |
| `"string type" "conductor"` <br>`"rgb reflectance" [ 0.60384 0.60383 0.60383 ]` <br>`"bool remaproughness" [ false ]` <br>`"float roughness" [ 0.01 ] ` | `"string type" "conductor"` <br>`"rgb reflectance" [ 0.60384 0.60383 0.60383 ]` <br>`"bool remaproughness" [ false ]` <br>`"texture roughness" "Tex_checker_953993130447_scale"`|
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_textured_reflectance.png" width="400"/>](../wiki/images/shaders/conductor_textured_reflectance.png) | Image example in progress..                                  |
| We can map the parameter 'reflectance', using any<br>'spectrum' texture. Because the Coordinates are set<br>as UV we can use the parameter 'Scale' to manage<br> the appearance of the checker's. | Short explanation text and user-cases here                   |
| Example code in progress..                                   | Example code in progress..                                   |

### Coated Conductor

This material model scattering due to a dielectric interface layer above, and a conductor base layer. <br>Scattering and absorption in the medium between the interface and the base layer can also be specified. <br>This is useful both for modeling metals with a glazing as well as metals with a tarnish layer.

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/coated_conductor_base.png" width="400"/>](../wiki/images/shaders/coated_conductor_base.png) | Example in progress..|
| :--- | :--- |
| The shader basic where we model the appearance<br>with the parameter Reflectance due that 'eta' and 'k' <br>are configured as None. In addition, the value of the<br> Albedo value is ignored since it is controlled by the<br>parameter Thickness that also is set as 0. | Short explanation text and user-cases here |
| `"string type" "coatedconductor"` <br>`"integer maxdepth" [ 10 ]` <br> `"integer nsamples" [ 1 ]` <br>`"float thickness" [ 0.0 ]` <br>`"bool remaproughness" [ false ]` <br>`"float interface.roughness" [0.01]` <br>`"rgb albedo" [ 0.60383 0.60383 0.60384 ]` <br>`"float conductor.roughness" [ 0.01 ]` <br>`"spectrum conductor.eta" [ "metal-Ag-eta" ]` <br>`"spectrum conductor.k" [ "metal-Ag-k" ]` <br>`"float g" [ 0.0 ]` | Example in progress..|

### Mix

This material can be used to select between two materials using a texture or to blend between them. More<br> than two materials can be blended using "mix" materials that themselves blend between other "mix" materials.

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/mix_base.png" width="400"/>](../wiki/images/shaders/mix_base.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/mix_textured_amount.png" width="430"/>](../wiki/images/shaders/mix_textured_amount.png) |
| :---- | :---- |
| When not any or not valid material node is connected,<br> the plug-in creates a both 'diffuse' materials <br>using the color defined in the Mix node interface. | We can map the 'Amount' parameter to a 'float' <br>texture although there are some limitations with <br>some complex textures and the Wavefront integrator. |
| `"string type" "mix"` <br>`"string materials" ["One_15531" "Two_15661"]` <br>`"float amount" [ 0.5 ]` | `"string type" "mix"` <br>`"string materials" ["One_15531" "Two_15661"]` <br>`"texture amount" "Tex_checker_97252_scale"`|
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/mix_textured_amount_imagemap.png" width="400"/>](../wiki/images/shaders/mix_textured_amount_imagemap.png)||
| Another example of using a texture for the parameter<br> `Amount`, in this case, with a `Imagemap` that<br> can be managed by the `Wavefront` integrator||

### Measured

This material can be used with materials that use the representation described in Dupuy and Jakob's paper<br> [An Adaptive Parameterization for Efficient Material Acquisition and Rendering](https://rgl.epfl.ch/publications/Dupuy2018Adaptive). <br>A wide variety of such materials are available in the [RGB Material Database](http://rgl.epfl.ch/materials/).

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/measured.png" width="400"/>](../wiki/images/shaders/measured.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/measured_file_list.png" width="160"/>](../wiki/images/shaders/measured_file_list.png) |
| :--- | :--- |
| The Blender plugin includes a variety of these ".bsdf" files. | We added an interface in the node to select the .bsdf file. |
| `"string type" "measured"` <br>`"string filename" "some_file.bsdf"` | |
