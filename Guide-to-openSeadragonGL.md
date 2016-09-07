# openSeadragonGL methods
##`seaGL = new openSeadragonGL(options` \<optional\>`)`

| `options`       | Type   | About             | Default        | 
|--------------|--------|-------------------|----------------| 
| `vShader`    | String | file path         | 'vShader.glsl' | 
| `fShader`   | String | file path         | 'fShader.glsl' | 
| `tile\_size` | String | glsl uniform name | 'u\_tile\_size'| 
| `tile\_pos`  | String | glsl uniform name | 'a\_tile\_pos' | 


###`seaGL.addHandler(_eventName_, _tile-handler_ \<optional\>)`

| Parameter        | Type     | About                                    | 
|------------------|----------|------------------------------------------| 
| `eventName`      | String   | "tile-drawing" or "tile-loaded"          | 
| `tile-handler`   | Function | If none— sends each tile to shaders once | 

* ***`tile-handler(_callback_, _event_)`***

| Parameter  | Type     | About                                                                | 
|------------|----------|----------------------------------------------------------------------| 
| `callback` | Function | Write `callback(event)` to use `seaGL` shaders on the tile         | 
| `event`    | Object   | openSeadragon event for ['tile-drawing'][11] or ['tile-loaded'][12]  | 

###`seaGL.addHandler(_eventName_, _gl-handler_)`

| Parameter        | Type     | About                                    | 
|------------------|----------|------------------------------------------| 
| `eventName`      | String   | "gl-drawing" or "gl-loaded"              | 
| `gl-handler`     | Function | Needed for custom access to the webGL API| 

* **`gl-handler(_viaGL_, _event-object_)`**

| Parameter      | Type        | About                                                                | 
|----------------|-------------|----------------------------------------------------------------------| 
| `viaGL`        | viaWebGL    | Get or set any attributes given in the [viaWebGL Guide][13]          | 
| `event-object` | Object      | See **`event-object type chart`** below                                | 

| `event-object type chart` | called on 'tile-drawing' | called on 'tile-loaded' | 
|------------------------|--------------------------|-------------------------| 
| **event 'gl-loaded'**  | WebGLProgram             | WebGLProgram            | 
| **event 'gl-drawing'** | HTMLCanvasElement        | HTMLImageElement        | 

###`seaGL.button(_options_)`

| Option     | Type     | About                                    | Default                | 
|------------|----------|------------------------------------------|------------------------| 
| `onClick`  | Function | button-handler function                  | _seaGL.shade_          | 
| `tooltip`  | String   | Custom button description                | null                   | 
| `prefix`   | String   | Filepath for all icons in openSeadragon  | ''                     | 
| `name`     | String   | String begins all icons for added button | 'tool'                 | 
| `srcRest`  | String   | `prefix` + `name` +'\_rest.png'          | 'tool\_rest.png'       | 
| `srcHover` | String   | `prefix` + `name` +'\_hover.png'         | 'tool\_hover.png'      | 
| `srcDown`  | String   | `prefix` + `name` +'\_pressed.png'       | 'tool\_pressed.png'    | 
| `srcGroup` | String   | `prefix` + `name` +'\_grouphover.png'    | 'tool\_grouphover.png' | 

[11]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#.event:tile-drawing
[12]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#.event:tile-loaded
[13]: https://github.com/thejohnhoffer/viaWebGL/wiki/Guide-to-viaWebGL