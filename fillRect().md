### Syntax

    this.fillRect(left, top, width, height, color);

### Parameters

`left` (pw units) The location of the left edge of the rectangle.

`top` (ph units) The location of the top edge of the rectangle.

`width` (pw units) The width of the rectangle.

`height` (pw units) The height of the rectangle.

`color` (string) The color used to fill the rectangle.

### Return value

This function does not return a value.

### Description

Draws a rectangle which is `width` wide and `height` tall, with the upper left corner at point (`left`,`top`), filled with the color `color`.

Note that this function draws a solid rectangle; to draw the outline of a rectangle, use `drawRect()`. To draw a rectangle that is both filled and outlined, call `fillRect()` and then `drawRect()` with the same position and dimensions.