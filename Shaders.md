#### Credits:
The scene used here is a modified version of the original 'Automotive paint shader' for Cycles in [blendswap](https://blendswap.com/blend/31555)

### Diffuse

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/diffuse_base.png" width="400"/>](../wiki/images/shaders/diffuse_base.png) | Example in progress.. | Example in progress.. |
| :--- | :--- | :--- |
| Small explanation text and user-cases here  | Small explanation text and user-cases here | Small explanation text and user-cases here |
| `"string type" "diffuse"` <br> `"rgb reflectance" [ 0.8 0.8 0.8 ]` | Example in progress.. | Example in progress.. |


### Diffuse Transmission

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/transmission_base.png" width="400"/>](../wiki/images/shaders/transmission_base.png)| Example in progress.. | Example in progress.. |
| :--- | :--- | :--- |
| Small explanation text and user-cases here | More text here | More text here |
|Shader code example: <br> `"string type" "diffusetransmission"` <br> `"float scale" [ 50.0 ]` <br> `"rgb reflectance" [ 0.0 0.0 0.0 ]` <br> `"rgb transmittance" [ 1.0 1.0 1.0 ]`|||

### Conductor

| [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_base.png" width="400"/>](../wiki/images/shaders/conductor_base.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_textured_roughness.png" width="400"/>](../wiki/images/shaders/conductor_textured_roughness.png) | [<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/conductor_textured_reflectance.png" width="400"/>](../wiki/images/shaders/conductor_textured_reflectance.png) |
| :--- | :--- | :--- |
| Small explanation text and user-cases here | We can map the 'roughness' parameter with any <br> float texture, such as 'Checkerboard' where, value<br>  1.0 produces a completely rough surface and <br> 0.0 a completely shiny surface. | Same case for the 'reflectance' value, using any <br> 'spectrum' type texture |
| `"string type" "conductor"` <br> `"rgb reflectance" [ 0.603843 0.603837 0.603831 ]` <br> `"bool remaproughness" [ false ]` <br> `"float roughness" [0.01] ` | Example of shader code here | Example of shader code here |

### Coated Conductor

[<img src="https://github.com/pbrt4bounty/pbrt-v4/wiki/images/shaders/coated_conductor_base.png" width="400"/>](../wiki/images/shaders/coated_conductor_base.png)

Shader code:
``` lua
MakeNamedMaterial "outball"
	"string type" "coatedconductor"
	"integer maxdepth" [ 10 ]
	"integer nsamples" [ 1 ]
	"float thickness" [0.0001]
	"bool remaproughness" [ false ]
	"float interface.roughness" [0.01]
	"rgb albedo" [ 0.603831 0.603837 0.603843 ]
	"float conductor.roughness" [0.01]
	"spectrum conductor.eta" [ "metal-Ag-eta" ]
	"spectrum conductor.k" [ "metal-Ag-k" ]
	"float g" [0.0]
```