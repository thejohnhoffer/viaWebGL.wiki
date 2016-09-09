## Overview
### This site hosts code, demos, and guides for two image processing scripts:
* __viaWebGL__: A standalone kit lets you quickly run [GLSL shaders][4] on an Image or Canvas.
* __openSeadragonGL__: With [__openSeadragon__][5] and __viaWebGL__, this plugin lets you run [GLSL shaders][4] on many kinds of [big zoomable images][8].

### How the code works:
* **viaWebGL** renders each tile to the offscreen `WebGLRenderingContext`
* Then **openSeadragonGL** sends the rendered tile into the drawn Canvas via
    * On the `'tile-drawing'` event of `OpenSeadragon.Viewer`
        * `CanvasRenderingContext2D.drawImage(WebGLRenderingContext.canvas)`
        * (Sets the WebGL context's canvas directly to the visible tile's 2D canvas)
    * On the `'tile-loaded'` event of `OpenSeadragon.Viewer`
        * `HTMLImageElement.src = WebGLRenderingContext.canvas.toDataURL()`
        * (Sets the WebGL context's canvas to a string as an image source)

## Read the [guide to openSeaDragonGL][2]
**[Get all the code][10] — [See the source][14]**

Live example [Source][16] and [Demo][18]

## Read the [guide to viaWebGL][1]
**[Get the code][11] — [See the source][15]**

Live example [Source][17] and [Demo][19]

[1]: https://github.com/thejohnhoffer/viaWebGL/wiki/Guide-to-viaWebGL
[2]: https://github.com/thejohnhoffer/viaWebGL/wiki/Guide-to-openSeadragonGL
[4]: http://webglfundamentals.org/webgl/lessons/webgl-shaders-and-glsl.html
[5]: https://openseadragon.github.io
[8]: https://openseadragon.github.io/#examples-and-features

[10]: https://github.com/thejohnhoffer/viaWebGL/releases/download/v1/openSeadragonGL-bundle_v1.zip
[11]: https://github.com/thejohnhoffer/viaWebGL/releases/download/v1/viaWebGL_v1.zip
[14]: https://github.com/thejohnhoffer/viaWebGL/blob/master/tools/openSeadragonGL.js
[15]: https://github.com/thejohnhoffer/viaWebGL/blob/master/tools/viaWebGL.js

[16]: https://github.com/thejohnhoffer/viaWebGL/tree/master/demo/dzi
[17]: https://github.com/thejohnhoffer/viaWebGL/tree/master/demo/svg
[18]: https://thejohnhoffer.github.io/viaWebGL/demo/dzi/index.html
[19]: https://thejohnhoffer.github.io/viaWebGL/demo/svg/index.html

[20]: https://github.com/thejohnhoffer/viaWebGL/releases/download/v1/shaders_v1.zip
