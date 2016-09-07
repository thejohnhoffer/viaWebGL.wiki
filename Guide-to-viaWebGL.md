# viaWebGL attributes
| Options       | Type   | About             | Default        | 
|--------------|--------|-------------------|----------------| 
| `vShader`    | String | file path         | 'vShader.glsl' | 
| `fShader`   | String | file path         | 'fShader.glsl' | 
| `tile_size` | String | glsl uniform name | 'u\_tile\_size'| 
| `tile_pos`  | String | glsl uniform name | 'a\_tile\_pos' | 
| `height`  | Number | value of `u_tile_size.y` | 128 | 
| `width`  | Number | value of `u_tile_size.x` | 128 | 

# openSeadragonGL methods
#`seaGL = new viaWebGL(<options>)`
`<options>` can have keys for any viaWebGL attributes.
