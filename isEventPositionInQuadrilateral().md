### Syntax

    isInArea = this.isEventPositionInQuadrilateral(event, x1, y1, x2, y2, x3, y3);

### Parameters

`event` (object) A JavaScript mouse or touch event, as passed to a callback function by an event handler.

`x1` (pw units) The horizontal coordinate of the first vertex of the quadrilateral to test against.

`y1` (ph units) The vertical coordinate of the first vertex of the quadrilateral to test against.

`x2` (pw units) The horizontal coordinate of the second vertex of the quadrilateral to test against.

`y2` (ph units) The vertical coordinate of the second vertex of the quadrilateral to test against.

`x3` (pw units) The horizontal coordinate of the third vertex of the quadrilateral to test against.

`y3` (ph units) The vertical coordinate of the third vertex of the quadrilateral to test against.

`x4` (pw units) The horizontal coordinate of the fourth vertex of the quadrilateral to test against.

`y4` (ph units) The vertical coordinate of the fourth vertex of the quadrilateral to test against.

### Return value

`isInArea` (boolean) Whether or not the passed mouse, touch or pen event is within the quadrilateral described by the passed coordinates.

### Description

Returns true if the mouse, touch or pen event passed as `event` occurred within the quadrilateral with vertices (`x1`,`y1`), (`x2`,`y2`), (`x3`,`y3`) and (`x4`,`y4`). Note that this function only works with quadrilaterals where both diagonals are completely enclosed within the shape's area; for concave, boomerang like shapes, consider testing multiple component triangles using `isEventPositionInTriangle()`.
