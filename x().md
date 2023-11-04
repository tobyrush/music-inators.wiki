### Syntax

    pixelValue = this.x(pwValue);

### Parameters

`pwValue` (pw units) A horizontal coordinate.

### Return value

`pixelValue` (number) The corresponding X value in actual pixels.

### Description

`x()` returns the actual X coordinate in pixels, relative to the upper left-hand corner of the inator, that corresponds to the pw unit — the percentage of the inator's width — passed in `pwValue`.

This function is used by the `Inator` parent object internally and can be accessed for advanced functions. Because the inator's built-in drawing methods are designed to accept pw units and ph units as coordinates, there is generally no need to use absolute pixel values, which will change depending upon the user's window size, orientation, and screen resolution.