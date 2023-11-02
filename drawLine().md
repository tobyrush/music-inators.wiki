### Syntax

    this.drawLine(x1, y1, x2, y2, color, lineWidth,[removeBlurring]);

### Parameters

`x1` (pw units) The horizontal coordinate for the starting point of the line.

`y1` (ph units) The vertical coordinate for the starting point of the line.

`x2` (pw units) The horizontal coordinate for the end point of the line.

`y2` (pw units) The vertical coordinate for the end point of the line.

`color` (string) The color of the line.

`lineWidth` (pw units) The width of the line.

`removeBlurring` (boolean) Whether or not to remove anti-aliasing, which causes lines to appear smooth. This parameter is optional; if omitted, its default value is `false`.

### Return value

This function does not return a value.

### Description

Draws a line of width lineWidth from (`x1`,`y1`) to (`x2`,`y2`) using color `color`.

The `removeBlurring` parameter is normally set to `false`, so lines appear smooth on screen. However, in some cases, anti-aliasing can cause straight lines to appear uneven; setting `removeBlurring` to `true` will cause them to appear crisp and consistent.

To draw a path of multiple lines, use `drawShape()`, which joins individual strokes together.