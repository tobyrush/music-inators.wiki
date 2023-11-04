### Syntax

    coordinates = this.getEventPosition(event);

### Parameters

`event` (object) A JavaScript mouse, touch or pen event, as passed to a callback function by an event handler.

### Return value

`coordinates` (array) An array in the form `[x, y]`, where `x` and `y` represent the horizontal and vertical coordinates, respectively, of the event's location within the inator canvas, relative to the upper left-hand corner of the inator canvas, and expressed as percentages of the inator's width and height, respectively.

### Description

`getEventPosition()` takes a mouse, touch or pen event and returns the location of the event expressed in pw units and ph units. When used in a mouse or touch event handler, this will provide the coordinates of the event which correspond to inator drawing routines.