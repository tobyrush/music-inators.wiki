### Syntax

    this.fillShape(coordinates, color);

### Parameters

`coordinates` (array) An array containing a list of the shape's vertices in the form:

`[[x1, y1], [x2, y2], ..., [xN, yN]]`

...where `xN` is the horizontal coordinate and `yN` is the vertical coordinate of each vertex. `xN` and `yN` are given in pw units and ph units, respectively.

`color` (string) The color used to fill the shape.

### Return value

This function does not return a value.

### Description

Draws a shape by connecting the points in the array `coordinates` filled with the color `color`.

If `closePath` is `true`, the last point will be connected back to the first point, creating a closed shape. Note that leaving `closePath` as `false` and simply adding the beginning point to the end of the `coordinates` array will not have the same effect, as the last to points will not be joined into a vertex.

Note that this function draws a solid shape; to draw the outline of a shape, use `drawShape()`. To draw a shape that is both filled and outlined, call `fillShape()` and then `drawShape()` with the same position and radius.