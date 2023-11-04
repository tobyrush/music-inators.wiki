### Syntax

    this.fillCircle(x, y, width, radius, color);

### Parameters

`x` (pw units) The horizontal coordinate for the center of the circle.

`y` (ph units) The vertical coordinate for the center of the circle.

`radius` (pw units) The radius of the circle.

`color` (string) The color used to fill the circle.

### Return value

This function does not return a value.

### Description

Draws a circle centered at point (`x`,`y`), filled with the color `color`.

Note that this function draws a solid circle; to draw the outline of a circle, use `drawCircle()`. To draw a circle that is both filled and outlined, call `fillCircle()` and then `drawCircle()` with the same position and radius.