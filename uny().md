### Syntax

    phValue = this.uny(pixelValue);

### Parameters

`pixelValue` (number) A vertical coordinate in actual pixels.

### Return value

`phValue` (ph units) The corresponding Y value as a percentage of inator height.

### Description

`uny()` returns the ph unit — the percentage of the inator's height —, relative to the upper left-hand corner of the inator, that corresponds to the actual Y coordinate in pixels passed in `pixelValue`.

This function is used by the `Inator` parent object internally and can be accessed for advanced functions. Because the inator's built-in drawing methods are designed to accept pw units and ph units as coordinates, there is generally no need to use absolute pixel values, which will change depending upon the user's window size, orientation, and screen resolution.