### Syntax

    isInArea = this.isEventPositionInTriangle(event, x1, y1, x2, y2, x3, y3);

### Parameters

`event` (object) A JavaScript mouse or touch event, as passed to a callback function by an event handler.

`x1` (pw units) The horizontal coordinate of the first vertex of the triangle to test against.

`y1` (ph units) The vertical coordinate of the first vertex of the triangle to test against.

`x2` (pw units) The horizontal coordinate of the second vertex of the triangle to test against.

`y2` (ph units) The vertical coordinate of the second vertex of the triangle to test against.

`x3` (pw units) The horizontal coordinate of the third vertex of the triangle to test against.

`y3` (ph units) The vertical coordinate of the third vertex of the triangle to test against.

### Return value

`isInArea` (boolean) Whether or not the passed mouse, touch or pen event is within the triangle described by the passed coordinates.

### Description

Returns true if the mouse, touch or pen event passed as event occurred within the triangle with vertices (`x1`,`y1`), (`x2`,`y2`) and (`x3`,`y3`).
