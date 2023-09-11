The Halftone node can give the image a halftone-like effect, either colored or grayscale, with three different possible shapes.

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/15003a65-f150-441b-a59e-5dfbb0a3cc40)

![image](https://github.com/Ar7ific1al/invokeai-retroizeinode/assets/2306586/7080200f-7ce6-421e-b98d-02e11effa90b)

### Inputs
- Image: Image to apply halftone to
- Shape: Shape of the halftone effect. Circle, square, or triangle. (Default: Circle)
- Size: The diameter, in pixels, of the shape.
- Rotation: The rotation, in degrees, of the shape. Not important for circles. **Ignored if Random Rotation is on!**
- Random Rotation: Apply a random rotation within `Rotation Threshold` degrees. **Ignores Rotation parameter!**
- Rotation Threshold: Amount to rotate the shape when `Random Rotation` is switched on. E.g. if set to 90, the shape will be rotated randomly between 0 and 90 degrees.
- Jitter: Threshold for random size of the shape. E.g. if `Size` is 8, and `Jitter` is 3, the size of each shape will vary between 5 and 11 pixels in diameter.
- Overlay: Overlay the halftone image on the color image, producing a colored halftone image.