# openSeadragonGL methods
##seaGL = new openSeadragonGL(_options_ \<optional\>)

| Option       | Type   | About             | Default        | 
|--------------|--------|-------------------|----------------| 
| _vShader_    | String | file path         | 'vShader.glsl' | 
| _fShader_    | String | file path         | 'fShader.glsl' | 
| _tile\_size_ | String | glsl uniform name | 'u\_tile\_size'| 
| _tile\_pos_  | String | glsl uniform name | 'a\_tile\_pos' | 


###seaGL.addHandler(_eventName_, _tile-handler_ \<optional\>)

| Parameter        | Type     | About                                    | 
|------------------|----------|------------------------------------------| 
| _eventName_      | String   | "tile-drawing" or "tile-loaded"          | 
| _tile-handler_   | Function | If none— sends each tile to shaders once | 

* ***tile-handler(_callback_, _event_)***

| Parameter  | Type     | About                                                                | 
|------------|----------|----------------------------------------------------------------------| 
| _callback_ | Function | Write _callback_(_event_) to use _seaGL_ shaders on the tile         | 
| _event_    | Object   | openSeadragon event for ['tile-drawing'][11] or ['tile-loaded'][12]  | 

###seaGL.addHandler(_eventName_, _gl-handler_)

| Parameter        | Type     | About                                    | 
|------------------|----------|------------------------------------------| 
| _eventName_      | String   | "gl-drawing" or "gl-loaded"              | 
| _gl-handler_     | Function | Needed for custom access to the webGL API| 

* **gl-handler(_viaGL_, _event-object_)**

| Parameter      | Type        | About                                                                | 
|----------------|-------------|----------------------------------------------------------------------| 
| _viaGL_        | viaWebGL    | Get or set any of the attributes listed in the [viaWebGLGuide][13]   | 
| _event-object_ | Object      | See _event-object_ type chart below                                  | 

* **_event-object_ type chart**

| _gl-handler_       | called on 'tile-drawing' | called on 'tile-loaded' | 
|--------------------|--------------------------|-------------------------| 
| **event 'gl-loaded'**  | WebGLProgram             | WebGLProgram            | 
| **event 'gl-drawing'** | HTMLCanvasElement        | HTMLImageElement        | 

###seaGL.button(_options_)

| Option     | Type     | About                                    | Default                | 
|------------|----------|------------------------------------------|------------------------| 
| _onClick_  | Function | button-handler function                  | _seaGL.shade_          | 
| _tooltip_  | String   | Custom button description                | null                   | 
| _prefix_   | String   | Filepath for all icons in openSeadragon  | ''                     | 
| _name_     | String   | String begins all icons for added button | 'tool'                 | 
| _srcRest_  | String   | _prefix_ + _name_ +'\_rest.png'          | 'tool\_rest.png'       | 
| _srcHover_ | String   | _prefix_ + _name_ +'\_hover.png'         | 'tool\_hover.png'      | 
| _srcDown_  | String   | _prefix_ + _name_ +'\_pressed.png'       | 'tool\_pressed.png'    | 
| _srcGroup_ | String   | _prefix_ + _name_ +'\_grouphover.png'    | 'tool\_grouphover.png' | 

[11]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#.event:tile-drawing
[12]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#.event:tile-loaded
[13]: https://github.com/thejohnhoffer/viaWebGL/wiki/Guide-to-viaWebGL