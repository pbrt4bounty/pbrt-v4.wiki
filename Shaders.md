#### Credits:
The scene used here is a modified version of the original 'Automotive paint shader' for Cycles in [blendswap](https://blendswap.com/blend/31555)

### Diffuse

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/diffuse_base.png" width="400"/>](../wiki/images/shaders/diffuse_base.png) | Example in progress.. |
| :--- | :--- |
| Small explanation text and user-cases here  | Small explanation text and user-cases here |
| `"string type" "diffuse"` <br> `"rgb reflectance" [ 0.8 0.8 0.8 ]` | Example in progress.. |


### Diffuse Transmission

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/transmission_base.png" width="400"/>](../wiki/images/shaders/transmission_base.png)| Example in progress.. |
| :--- | :--- |
| Short explanation text and user-cases here | Short explanation text and user-cases here |
|Shader code example: <br> `"string type" "diffusetransmission"` <br> `"float scale" [ 50.0 ]` <br> `"rgb reflectance" [ 0.0 0.0 0.0 ]` <br> `"rgb transmittance" [ 1.0 1.0 1.0 ]`||

### Conductor

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_base.png" width="400"/>](../wiki/images/shaders/conductor_base.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_textured_roughness.png" width="400"/>](../wiki/images/shaders/conductor_textured_roughness.png) |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| Short explanation text and user-cases here                   | We can map the 'roughness' parameter with <br> any float texture, such as 'Checkerboard' <br> where, value 1.0 produces a completely rough <br> surface and 0.0 a completely shiny surface. |
| `"string type" "conductor"` <br> `"rgb reflectance" [ 0.60384 0.60383 0.60383 ]` <br> `"bool remaproughness" [ false ]` <br> `"float roughness" [0.01] ` | Example code in progress..                                   |
| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_textured_reflectance.png" width="400"/>](../wiki/images/shaders/conductor_textured_reflectance.png) | Image example in progress..                                  |
| We can map the 'reflectance' parameter, using any <br>'spectrum' type texture | Short explanation text and user-cases here                   |
| Example code in progress..                                   | Example code in progress..                                   |

### Coated Conductor

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/coated_conductor_base.png" width="400"/>](../wiki/images/shaders/coated_conductor_base.png) | Example in progress..|
| :--- | :--- |
| Short explanation text and user-cases here | Short explanation text and user-cases here |
| `"string type" "coatedconductor"` <br>`"integer maxdepth" [ 10 ]` <br> `"integer nsamples" [ 1 ]` <br> `"float thickness" [0.0001]` <br>`"bool remaproughness" [ false ]` <br> `"float interface.roughness" [0.01]` <br>`"rgb albedo" [ 0.60383 0.60383 0.60384 ]` <br>`"float conductor.roughness" [0.01]` <br>`"spectrum conductor.eta" [ "metal-Ag-eta" ]` <br>`"spectrum conductor.k" [ "metal-Ag-k" ]` <br>`"float g" [0.0]` | Example in progress..|
