### Syntax

    pwValue = this.distance(x1, y1, x2, y2);

### Parameters

`x1` (pw units) The horizontal coordinate of the first point.

`y1` (ph units) The vertical coordinate of the first point.

`x2` (pw units) The horizontal coordinate of the second point.

`y2` (ph units) The vertical coordinate of the second point.

### Return value

`pwValue` (pw units) The distance between the first and second points, expressed as a percentage of inator width.

### Description

`distance()` returns the distance between two points on the inator canvas, expressed as a percentage of the inator's width. To convert this measurement to ph units, use `scaleXToY()`.