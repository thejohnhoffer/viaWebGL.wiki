## openSeadragonGL methods
###seaGL = new openSeadragonGL(_options_ \<optional\>)

###seaGL.addHandler(_eventName_, _tile-handler_ \<optional\>)

| Parameter        | Type     | About                                    | 
|------------------|----------|------------------------------------------| 
| _eventName_      | String   | "tile-drawing" or "tile-loaded"          | 
| _tile-handler_   | Function | If none— sends each tile to shaders once | 

###tile-handler(_callback_, _event_)

| Parameter  | Type     | About                                                                | 
|------------|----------|----------------------------------------------------------------------| 
| _callback_ | Function | Write _callback_(_event_) to use _seaGL_ shaders on the current tile | 
| _event_    | Object   | openSeadragon event for ['tile-drawing'][11] or ['tile-loaded'][12]  | 

[11]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#.event:tile-drawing
[12]: https://openseadragon.github.io/docs/OpenSeadragon.Viewer.html#.event:tile-loaded