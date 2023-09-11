Get Palette will get a color palette from an input image. Thise node has two variants: Simple and Advanced.

The following image was used with each of the nodes below.

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/c784e438-8c84-4414-8c7d-2cad62a38f89)

## Get Palette
![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/5b0fc04c-6ad0-40c0-a39f-7683b696ee74)

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/f0038f80-c667-4b5e-925e-d47daf9ce50a)

### Inputs
- Image: Image to get a peltte from

## Get Palette (Advanced)
![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/b88537a6-53e9-4731-a78a-d64e8bde7a28)

The advanced Get Palette node offers advanced users the ability to export the palette to a specific location on their system, optionally with a specific file name. This is useful for instance if you would rather have your palettes exported to a central location rather than to your InvokeAI gallery, for example to a dedicated palettes folder which you use for other applications such as Photoshop, Aseprite, or other applications which can make use of indexed palette images.

### Inputs
- Image: Image to get a palette from
- Export: Whether to export the palette to a user-specified location. If Export is switched off, the palette image will be saved only to the InvokeAI gallery.
- Path: If Export is switched on, the palette will be saved to this location. Expects a full file path, e.g. `C:\Some\Path`
- Name: If Export is switched on, the palette will be saved with this name. Name can be left blank and the palette will be given a name automatically. `.PNG` is not required to be part of the name.