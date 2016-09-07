# viaWebGL attributes
| Options       | Type   | About             | Default        | 
|--------------|--------|-------------------|----------------| 
| `vShader`    | String | file path         | 'vShader.glsl' | 
| `fShader`   | String | file path         | 'fShader.glsl' | 
| `tile_size` | String | glsl uniform vec2 | 'u\_tile\_size'| 
| `tile_pos`  | String | glsl varying vec2 | 'a\_tile\_pos' | 
| `pos`  | String | glsl varying vec2 | 'a\_pos' | 
| `height`  | Number | value of `u_tile_size.y` | 128 | 
| `width`  | Number | value of `u_tile_size.x` | 128 | 
| `gl-drawing`  | Function | Set to custom `gl-handler` | (e) => e | 
| `gl-loaded`  | Function | Set to custom `gl-handler` | (e) => e | 

# openSeadragonGL methods
#`viaGL = new viaWebGL(<options>)`
`<options>` can have keys for any viaWebGL attributes.

##`viaGL.init()`
Call when all viaGL attributes have been set as needed.

###`gl-handler(viaGL, event-object)`
Usage: `viaGL['gl-drawing'] = gl-handler` or `viaGL['gl-loaded'] = gl-handler`

| Parameter      | Type        | About                                                                | 
|----------------|-------------|----------------------------------------------------------------------| 
| `viaGL`        | viaWebGL    | Get or set any attributes given in the [viaWebGL Guide][13]          | 
| `event-object` | Object      | See **_event-object type chart_** below                                | 

| _event-object type chart_ | called on 'tile-drawing' | called on 'tile-loaded' | 
|------------------------|--------------------------|-------------------------| 
| **event 'gl-loaded'**  | WebGLProgram             | WebGLProgram            | 
| **event 'gl-drawing'** | HTMLCanvasElement        | HTMLImageElement        | 