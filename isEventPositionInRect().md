### Syntax

    isInArea = this.isEventPositionInRect(event, left, top, width, height);

### Parameters

`event` (object) A JavaScript mouse or touch event, as passed to a callback function by an event handler.

`left` (pw units) The horizontal coordinate of the upper left corner of the rectangle to test against.

`top` (ph units) The vertical coordinate of the upper left corner of the rectangle to test against.

`width` (pw units) The width of the rectangle to test against.

`height` (ph units) The height of the rectangle to test against.

### Return value

`isInArea` (boolean) Whether or not the passed mouse, touch or pen event is within the rectangle's area.

### Description

Returns true if the mouse, touch or pen event passed as event occurred within the rectangle described by `left`, `top`, `width` and `height`.
