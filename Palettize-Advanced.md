The Palettize node applies a color palette to images. These palettes can either be made yourself, acquired from various online sources such as [lospec](https://lospec.com/), or generated from images using either of the [Get Palette](https://github.com/Ar7ific1al/invokeai-retroizeinode/wiki/Get-Palette) nodes.

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/673ff421-1829-4d67-aaa0-4b4c5f37fd51)

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/2ce97b99-9981-4f65-85e7-76a73a454b00)

### Inputs
- Image: Image to Palettize
- Palette: Select a palette from the `palettes` directory located in the node pack's folder. This list updates at the start of InvokeAI. It cannot be updated except by restarting Invoke due to limitations.**
- Dither: Apply dithering. (Effect may not work as expected while `Prequantize` is switched on)
- Prequantize: Quantize using a different method prior to applying a palette. This crushes the image to 256 colors _before_ palettizing, and quantizes using the select3ed method. Note: Disables dither effect.
- Quantizer: The method for prequantizing.
### Palettes
Palettes should be indexed PNG images, otherwise they may not work as expected. The images should be one pixel tall and up to 256 pixels wide.

Additional palettes can either be created yourself, obtained from images using the Get Palette node, or retrieved from various online sources. One such online source is [lospec](https://lospec.com/palette-list), which has a ton of palettes available for download.