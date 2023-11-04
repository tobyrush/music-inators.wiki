### Syntax

    this.drawSqaure(left, top, width, color, lineWidth);

### Parameters

`left` (pw units) The location of the left edge of the square.

`top` (ph units) The location of the top edge of the square.

`width` (pw units) The length of the square's sides.

`color` (string) The color of the stroke used to draw the square.

`lineWidth` (pw units) The width of the stroke used to draw the square.

### Return value

This function does not return a value.

### Description

Draws a square with sides of `width`, with the upper left corner at point (`left`,`top`), using a stroke of width `lineWidth` and color `color`.

Because inator width and height units are based on the canvas proportions, this function simplifies drawing a perfect square by requiring only one measurement.

Note that this function draws the outline of a square; to draw a solid square, use `fillSquare()`. To draw a square that is both filled and outlined, call `fillSquare()` and then `drawSquare()` with the same position and dimensions.
