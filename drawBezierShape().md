### Syntax

    this.drawBezierShape(coordinates, color, lineWidth, [closePath] );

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

`color` (string) The color of the stroke used to draw the shape.

`lineWidth` (pw units) The width of the stroke used to draw the shape.

`closePath` (boolean, optional) Whether or not the last point in the shape's path will be connected back to the first point. If omitted, closePath defaults to `false`.

### Return value

This function does not return a value.

### Description

Draws a Bézier curve by using the path and control points in the array `coordinates`, using a stroke of width `lineWidth` and color `color`.

If `closePath` is `true`, the last point will be connected back to the first point with a straight line, creating a closed shape. To close a path with a curve, include the beginning point at the end of the array with the necessary control points, and set `closePath` to `true` to join the ends together.

Note that this function draws the outline of a shape; to draw a solid shape, use `fillBezierShape()`. To draw a shape that is both filled and outlined, call `fillBezierShape()` and then `drawBezierShape()` with the same position and radius.