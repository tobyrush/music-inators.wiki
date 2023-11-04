### Syntax

    this.fillArc(x, y, start, end, color);

### Parameters

`x` (pw units) The horizontal coordinate for the center of the circle from which the arc is drawn.

`y` (ph units) The vertical coordinate for the center of the circle from which the arc is drawn.

`radius` (pw units) The radius of the circle from which the arc is drawn.

`start` (number) The location on the circle to start drawing, given in degrees where `0` is the top of the circle and values increase clockwise.

`end` (number) The location on the circle to end drawing, given in degrees where `0` is the top of the circle and values increase clockwise.

`color` (string) The color used to fill the shape.

### Return value

This function does not return a value.

### Description

Draws a portion of a circle whose center is at (`x`,`y`) and whose radius is `radius`, starting at `start` and ending at `end`, filled with the color `color`.

The parameters `start` and `end` are given in degrees, where `0` is at the 12 o'clock position, `90` is at the 3 o'clock position, and so on. Drawing is always done clockwise from `start` to `end`.

Note that this function draws a solid circular segment; to draw the outline of a circular segment or a simple arc, use `drawArc()`. To draw a solid circular segment, use `fillArc()`. To draw a circular segment that is both filled and outlined, call `fillArc()` and then `drawArc()` with the same parameters, ensuring that `closePath` is set to `true`.