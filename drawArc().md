### Syntax

    this.drawArc(x, y, start, end, color, lineWidth, [closePath]);

### Parameters

`x` (pw units) The horizontal coordinate for the center of the circle from which the arc is drawn.

`y` (ph units) The vertical coordinate for the center of the circle from which the arc is drawn.

`radius` (pw units) The radius of the circle from which the arc is drawn.

`start` (number) The location on the circle to start drawing, given in degrees where `0` is the top of the circle and values increase clockwise.

`end` (number) The location on the circle to end drawing, given in degrees where `0` is the top of the circle and values increase clockwise.

`color` (string) The color of the stroke used to draw the shape.

`lineWidth` (pw units) The width of the stroke used to draw the shape.

`closePath` (boolean) Whether or not the chord of the arc will be drawn, creating a closed shape.

### Return value

This function does not return a value.

### Description

Draws a portion of a circle whose center is at (`x`,`y`) and whose radius is `radius`, starting at `start` and ending at `end`, using a stroke of width `lineWidth` and color `color`.

The parameters `start` and `end` are given in degrees, where `0` is at the 12 o'clock position, `90` is at the 3 o'clock position, and so on. Drawing is always done clockwise from `start` to `end`.

If `closePath` is `true`, the two ends of the arc will be connected with a chord line, creating a closed shape.

Note that this function draws the outline of the arc or, if `closePath` is `true`, the outline of a circular segment. To draw a solid circular segment, use `fillArc()`. To draw a circular segment that is both filled and outlined, call `fillArc()` and then `drawArc()` with the same parameters, ensuring that `closePath` is set to `true`.