### Syntax

    this.drawRoundSquare(left, top, width, radius, color, lineWidth);

### Parameters

`left` (pw units) The location of the left edge of the rounded square.

`top` (ph units) The location of the top edge of the rounded square.

`width` (pw units) The length of the rounded square's sides.

`radius` (pw units) The radius of the arc used to round the corners of the square.

`color` (string) The color of the stroke used to draw the rounded square.

`lineWidth` (pw units) The width of the stroke used to draw the rounded square.

### Return value

This function does not return a value.

### Description

Draws a square with sides of `width` and with corners rounded at a radius of `radius`, with the upper left corner at point (`left`,`top`), using a stroke of width `lineWidth` and color `color`.

Note that this function draws the outline of a rounded square; to draw a solid rounded square, use `fillRoundSquare()`. To draw a rounded square that is both filled and outlined, call `fillRoundSquare()` and then `drawRoundSquare()` with the same position and dimensions.