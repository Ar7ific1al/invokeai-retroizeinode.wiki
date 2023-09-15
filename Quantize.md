The Quantize node reduces colors of an image, giving them that retro feel.

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/de3d5cfb-6acb-4e5c-8dcb-0b7914fef443)

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/780bf7c8-61ac-49e1-bfdd-7988350f48ee)

### Inputs
- Image: Image to Quantize
- Colors: Number of colors to reduce the image to, up to a max of 256 colors.
- Method: How to quantize the image.
- Kmeans: I'm not sure what this does but have fun with it I guess. (It **does** have an effect, I'm just not sure exactly what it does!)
- Dither: Apply dithering to the image. Pillow's built-in quantizing does not allow applying dithering without a color palette. If this switch is enabled, the image will first be quantized the to `Colors` number of colors, then apply the color palette to the input image with dithering using the retrieved palette.