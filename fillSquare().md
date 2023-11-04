### Syntax

    this.fillSqaure(left, top, width, color);

### Parameters

`left` (pw units) The location of the left edge of the square.

`top` (ph units) The location of the top edge of the square.

`width` (pw units) The length of the square's sides.

`color` (string) The color used to fill the square.

### Return value

This function does not return a value.

### Description

Draws a square with sides of `width`, with the upper left corner at point (`left`,`top`), filled with the color `color`.

Because inator width and height units are based on the canvas proportions, this function simplifies drawing a perfect square by requiring only one measurement.

Note that this function draws a solid square; to draw the outline of a square, use `drawSquare()`. To draw a square that is both filled and outlined, call `fillSquare()` and then `drawSquare()` with the same position and dimensions.
