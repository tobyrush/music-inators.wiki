### Syntax

    isInArea = this.isEventPositionInCircle(event, x, y radius);

### Parameters

`event` (object) A JavaScript mouse or touch event, as passed to a callback function by an event handler.

`x` (pw units) The horizontal coordinate of the center of the circle to test against

`y` (ph units) The vertical coordinate of the center of the circle to test against.

`radius` (pw units) The radius of the circle to test against, expressed as a percentage of inator width.

### Return value

`isInArea` (boolean) Whether or not the passed mouse, touch or pen event is within the circle's area.

### Description

Returns true if the mouse, touch or pen event passed as event occurred within the circle centered at (`x`, `y`) with radius `radius`. Note that `radius` is expressed in pw units, which is consistent with `drawCircle()` and `fillCircle()`.
