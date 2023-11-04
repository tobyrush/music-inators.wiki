### Syntax

    this.drawCircle(x, y, width, radius, color, lineWidth);

### Parameters

`x` (pw units) The horizontal coordinate for the center of the circle.

`y` (ph units) The vertical coordinate for the center of the circle.

`radius` (pw units) The radius of the circle.

`color` (string) The color of the stroke used to draw the circle.

`lineWidth` (pw units) The width of the stroke used to draw the circle.

### Return value

This function does not return a value.

### Description

Draws a circle centered at point (`x`,`y`), using a stroke of width `lineWidth` and color `color`.

Note that this function draws the outline of a circle; to draw a solid circle, use `fillCircle()`. To draw a circle that is both filled and outlined, call `fillCircle()` and then `drawCircle()` with the same position and radius.