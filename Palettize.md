The Palettize node applies a color palette to images. These palettes can either be made yourself, acquired from various online sources such as [lospec](https://lospec.com/), or generated from images using either of the [Get Palette](https://github.com/Ar7ific1al/invokeai-retroizeinode/wiki/Get-Palette) nodes.

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/abd63a52-4bfa-4893-afe3-1e12543b0d87)

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/da211ec0-5d1e-4f34-8a52-24f41271431a)

### Inputs
- Image: Image to Palettize
- Palette Image: A palette image to use for palettizing the input image. **Will be ignored if a palette image is specified via Palette Path.**
- Palette Path: Path to a palette image not in your InvokeAI gallery. **Will bypass the Palete Image input and use the file specified by this path.**
- Dither: Apply dithering. (Effect may not work as expected while `Prequantize` is switched on)
- Prequantize: Quantize using a different method prior to applying a palette. This crushes the image to 256 colors _before_ palettizing, and quantizes using the select3ed method. Note: Disables dither effect.
- Quantizer: The method for prequantizing.
### Palettes
Palettes should be indexed PNG images, otherwise they may not work as expected. The images should be one pixel tall and up to 256 pixels wide.

Additional palettes can either be created yourself, obtained from images using the Get Palette node, or retrieved from various online sources. One such online source is [lospec](https://lospec.com/palette-list), which has a ton of palettes available for download.