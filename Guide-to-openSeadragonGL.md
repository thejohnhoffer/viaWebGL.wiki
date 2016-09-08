# openSeadragonGL attributes
| Attribute    | Type   | About             | Default        | 
|--------------|--------|-------------------|----------------| 
| `vShader`    | String | path/to/*.glsl or shader code | 'vShader.glsl' | 
| `fShader`   | String | path/to/*.glsl or shader code | 'fShader.glsl' | 
| `tile_size` | String | glsl uniform vec2 | 'u\_tile\_size'| 
| `tile_pos`  | String | glsl varying vec2 | 'a\_tile\_pos' | 
| `pos`  | String | glsl varying vec2 | 'a\_pos' | 
# openSeadragonGL methods

##`seaGL = new openSeadragonGL(openSD)`
**returns openSeadragonGL (chainable)**

| Parameter        | Type     | About                                    | 
|------------------|----------|------------------------------------------| 
| `openSD`         | OpenSeadragon.Viewer   | [Initialized][9] with [Options][10] | 

##`seaGL.init()`
**returns openSeadragonGL (chainable)**

Call when all seaGL attributes have been set as needed.

##`seaGL.addHandler(eventName, <tile-handler>)`
**returns None**

| Parameter        | Type     | About                                    | 
|------------------|----------|------------------------------------------| 
| `eventName`      | String   | "tile-drawing" or "tile-loaded"          | 
| `tile-handler`   | Function | If none— sends each tile to shaders once | 

Call to add a handler for each image on load or each tile on draw.

###`tile-handler(callback, event)`
**returns None**

| Parameter  | Type     | About                                                                | 
|------------|----------|----------------------------------------------------------------------| 
| `callback` | Function | Write `callback(event)` to use `seaGL` shaders on the tile         | 
| `event`    | Object   | openSeadragon event for ['tile-drawing'][11] or ['tile-loaded'][12]  | 

* Assign `seaGL.addHandler('gl-loaded', tile-handler)` to conditionally `callback(event)`.
* Assign `seaGL.addHandler('gl-drawing', tile-handler)` to conditionally `callback(event)`.

##`seaGL.addHandler(eventName, gl-handler)`
**returns None**

| Parameter        | Type     | About                                    | 
|------------------|----------|------------------------------------------| 
| `eventName`      | String   | "gl-drawing" or "gl-loaded"              | 
| `gl-handler`     | Function | Needed for custom access to the webGL API| 

Call to add a handler for each WebGL on loaded shaders or each draw call.

###`gl-handler(viaGL, event-object)`
**Returns None**

| Parameter      | Type        | About                                                                | 
|----------------|-------------|----------------------------------------------------------------------| 
| `viaGL`        | viaWebGL    | Get or set any attributes given in the [viaWebGL Guide][13]          | 
| `event-object` | Object      | See **_event-object type chart_** below                                | 

* Assign `seaGL.addHandler('gl-loaded', gl-handler)` to write webGL once with shaders.
* Assign `seaGL.addHandler('gl-drawing', gl-handler)` to write webGL per draw call.

| _event-object type chart_ | called on 'tile-drawing' | called on 'tile-loaded' | 
|------------------------|--------------------------|-------------------------| 
| **event 'gl-loaded'**  | WebGLProgram             | WebGLProgram            | 
| **event 'gl-drawing'** | HTMLCanvasElement        | HTMLImageElement        | 

##`seaGL.button(options)`
**returns None**

| Options     | Type     | About                                    | Default                | 
|------------|----------|------------------------------------------|------------------------| 
| `onClick`  | Function | button-handler function                  | `seaGL.shade`          | 
| `name`     | String   | String begins all icons                  | 'tool'                 | 
| `<prefix>`   | String   | Filepath for all icons                   | ''                     | 
| `<tooltip>`  | String   | Custom button description                | null                   | 
| `<srcRest>`  | String   | `prefix` + `name` +'\_rest.png'          | 'tool\_rest.png'       | 
| `<srcHover>` | String   | `prefix` + `name` +'\_hover.png'         | 'tool\_hover.png'      | 
| `<srcDown>`  | String   | `prefix` + `name` +'\_pressed.png'       | 'tool\_pressed.png'    | 
| `<srcGroup>` | String   | `prefix` + `name` +'\_grouphover.png'    | 'tool\_grouphover.png' | 

Call to add your carefully named button files to the openSeadragon Toolbar.

[9]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#Viewer
[10]: https://openseadragon.github.io/docs/OpenSeadragon.html#.Options
[11]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#.event:tile-drawing
[12]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#.event:tile-loaded
[13]: https://github.com/thejohnhoffer/viaWebGL/wiki/Guide-to-viaWebGL