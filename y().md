### Syntax

    pixelValue = this.y(phValue);

### Parameters

`phValue` (ph units) A vertical coordinate.

### Return value

`pixelValue` (number) The corresponding Y value in actual pixels.

### Description

`y()` returns the actual Y coordinate in pixels, relative to the upper left-hand corner of the inator, that corresponds to the ph unit — the percentage of the inator's height — passed in `phValue`.

This function is used by the `Inator` parent object internally and can be accessed for advanced functions. Because the inator's built-in drawing methods are designed to accept pw units and ph units as coordinates, there is generally no need to use absolute pixel values, which will change depending upon the user's window size, orientation, and screen resolution.