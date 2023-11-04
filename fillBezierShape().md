### Syntax

    this.drawBezierShape(coordinates, color);

### Parameters

`coordinates` (array) An array containing a list of the shape's path in the form:

    [[x1, y1],
      [cx2, cy2, dx2, dy2, x2, y2],
      [cx3, cy3, dx3, dy3, x3, y3],
      ...,
      [cxN, cyN, dxN, dyN, xN, yN]
    ]

In this array, (`x1`,`y1`) is the starting point for the path, and (`xN`,`yN`) represents the end point for each curve, (`cxN`,`cyN`) represents the first control point, and (`dxN`,`dyN`) represents the second control point, as shown in the diagram below.

![](https://tobyrush.com/book/text/dev/images/dev02-03.svg)

All `x` and `y` coordinates are given in pw units and ph units, respectively.

`color` (string) The color used to fill the shape.

### Return value

This function does not return a value.

### Description

Draws a Bézier curve by using the path and control points in the array `coordinates` filled with the color `color`.

If `closePath` is `true`, the last point will be connected back to the first point with a straight line, creating a closed shape. To close a path with a curve, include the beginning point at the end of the array with the necessary control points, and set `closePath` to `true` to join the ends together.

Note that this function draws a solid shape; to draw the outline of a shape, use `drawBezierShape()`. To draw a shape that is both filled and outlined, call `fillBezierShape()` and then `drawBezierShape()` with the same position and radius.