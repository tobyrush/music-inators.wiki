### Syntax

    this.enableMouseWheel(callback, resolution);

### Parameters

`callback` (function) A function which is called with the parameters (`deltaX`,`deltaY`) when the mousewheel is moved.

`resolution` (number) A scalar value applied to `deltaX` and `deltaY`. This parameter is optional; if omitted, it defaults to `1`.

### Return value

This function does not return a value.

### Description

`enableMouseWheel()` sets a callback function to respond to mousewheel movements which occur while the mouse is over the inator. The function passed as `callback` is itself passed two parameters, `deltaX` and `deltaY`, which show the relative movement of the mousewheel. Note that in callback functions, the value of `this` will refer to the inator object.

The values passed as `deltaX` and `deltaY` are scaled according to the value passed as `resolution`. If `resolution` is 1, the values are not scaled. If `resolution` is higher than 1, mousewheel movements will be exagerrated, and if `resolution` is between 0 and 1, they will be inhibited. Negative `resolution` values will reverse mousewheel direction.