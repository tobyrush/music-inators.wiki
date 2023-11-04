### Syntax

    this.drawRoundRect(left, top, width, height, radius, color, lineWidth);

### Parameters

`left` (pw units) The location of the left edge of the rounded rectangle.

`top` (ph units) The location of the top edge of the rounded rectangle.

`width` (pw units) The width of the rounded rectangle.

`height` (pw units) The height of the rounded rectangle.

`radius` (pw units) The radius of the arc used to round the corners of the rectangle.

`color` (string) The color of the stroke used to draw the rounded rectangle.

`lineWidth` (pw units) The width of the stroke used to draw the rounded rectangle.

### Return value

This function does not return a value.

### Description

Draws a rectangle which is `width` wide and `height` tall and with corners rounded at a radius of `radius`, with the upper left corner at point (`left`,`top`), using a stroke of width `lineWidth` and color `color`.

Note that this function draws the outline of a rounded rectangle; to draw a solid rounded rectangle, use `fillRoundRect()`. To draw a rounded rectangle that is both filled and outlined, call `fillRoundRect()` and then `drawRoundRect()` with the same position and dimensions.