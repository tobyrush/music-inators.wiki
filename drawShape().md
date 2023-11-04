### Syntax

    this.drawShape(coordinates, color, lineWidth, [closePath] );

### Parameters

`coordinates` (array) An array containing a list of the shape's vertices in the form:

`[[x1, y1], [x2, y2], ..., [xN, yN]]`

...where `xN` is the horizontal coordinate and `yN` is the vertical coordinate of each vertex. `xN` and `yN` are given in pw units and ph units, respectively.

`color` (string) The color of the stroke used to draw the shape.

`lineWidth` (pw units) The width of the stroke used to draw the shape.

`closePath` (boolean, optional) Whether or not the last point in the shape's path will be connected back to the first point. If omitted, closePath defaults to `false`.

### Return value

This function does not return a value.

### Description

Draws a shape by connecting the points in the array `coordinates`, using a stroke of width `lineWidth` and color `color`.

If `closePath` is `true`, the last point will be connected back to the first point, creating a closed shape. Note that leaving `closePath` as `false` and simply adding the beginning point to the end of the `coordinates` array will not have the same effect, as the last to points will not be joined into a vertex.

Note that this function draws the outline of a shape; to draw a solid shape, use `fillShape()`. To draw a shape that is both filled and outlined, call `fillShape()` and then `drawShape()` with the same position and radius.