### Syntax

    pwValue = this.unx(pixelValue);

### Parameters

`pixelValue` (number) A horizontal coordinate in actual pixels.

### Return value

`pwValue` (pw units) The corresponding X value as a percentage of inator width.

### Description

`unx()` returns the pw unit — the percentage of the inator's width —, relative to the upper left-hand corner of the inator, that corresponds to the actual X coordinate in pixels passed in `pixelValue`.

This function is used by the `Inator` parent object internally and can be accessed for advanced functions. Because the inator's built-in drawing methods are designed to accept pw units and ph units as coordinates, there is generally no need to use absolute pixel values, which will change depending upon the user's window size, orientation, and screen resolution.