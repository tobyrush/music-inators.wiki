### Syntax

    this.drawText(x, y, textString, size, [align], [style], [color], [rotateAmount], [rotatePointX], [rotatePointY], [fontName], [width], [resizeText], [wrapText], [lineSpacing]);

### Parameters

`x` (pw units) The horizontal coordinate for the origin point of the text string. By default, the origin point is at the upper left corner of the text string; if `align` is set to `"center"` or `"right"`, then the origin point will be in the upper center point or upper right corner, respectively.

`y` (ph units) The vertical coordinate for the origin point of the text string. By default, the origin point is at the upper left corner of the text string; if `align` is set to `"center"` or `"right"`, then the origin point will be in the upper center point or upper right corner, respectively.

`textString` (string) The text to be displayed on the canvas.

`size` (ph units) The vertical height of the text.

`align` (string, optional) How the text should be aligned with the origin point. Possible values are `"left"`, `"center"` and `"right"`. This parameter is optional; if missing, it defaults to `"left"`.

`style` (string, optional) The style of the text. Any CSS `font-style`, `font-weight` or `font-decoration` specifiers may be used, such as `"bold"` or `"italic"`. This parameter is optional; if omitted, it defaults to `"normal"`.

`color` (string, optional) The color of the text. This parameter is optional; if omitted, it defaults to `black`.

`rotateAmount` (number, optional) The number of degrees clockwise the text should be rotated. If `rotatePointX` and `rotatePointY` are not specified, the text is rotated around the origin point. This parameter is optional; if omitted, text will not be rotated.

`rotatePointX` (pw units, optional) The horizontal coordinate of the point around which the text should be rotated as specified in `rotateAmount`. This parameter is optional; if omitted, it defaults to the value given in `x`.

`rotatePointY` (ph units, optional) The vertical coordinate of the point around which the text should be rotated as specified in `rotateAmount`. This parameter is optional; if omitted, it defaults to the value given in `y`.

`fontName` (string, optional) The name of the typeface to use for the text string. This parameter is optional; if omitted, it defaults to `"sans-serif"`.

`width` (pw units, optional) The maximum width of the text string. This parameter is optional; if omitted, no maximum width will be enforced.

`resizeText` (boolean, optional) Whether or not text should be reduced in size to fit in the limit specified in `width`. This parameter is optional; if omitted, it defaults to `false`.

`wrapText` (boolean, optional) Whether or not to wrap the text to multiple lines if necessary to fit within the width specified in `width`. If this parameter is `true`, the `resizeText` parameter will be ignored. This parameter is optional; if omitted, it defaults to `true`.

`lineSpacing` (ph units, optional) The distance between multiple lines of text. This parameter is only used if `wrapText` is set to `true`. This parameter is optional; if omitted, it defaults to a value equal to 120% of `size`.

### Return value

This function does not return a value.

### Description

Draws the string `textString` at (`x`,`y`) at size `size`. Optional parameters allow specification of alignment, style, color, typeface and rotation.

The relationship of the text string to the origin point (`x`,`y`) depends on the value passed in `align`: in all cases, `y` indicates the top of the em square, which is normally just above the ascender line; the `x` value is at the left end, the horizontal center point, or the right end of the string for `align` values of `"left"`, `"center"` and `"right"`, respectively.

As is standard for web typography, the text height given in `size` is actually the height of the em square, which is slightly larger than the distance between ascenders and descenders.

Text can be rotated by using the `rotateAmount`, `rotatePointX` and `rotatePointY` parameters. The `rotateAmount` parameter specifies the number of degrees the text should be rotated clockwise around the origin point or, if included, the point (`rotatePointX`,`rotatePointY`).

If the `width` parameter is included, text is displayed so that it does not exceed the `width` value. If `resizeText` is `true`, this is done by reducing the font size; if `wrapText` is `true`, this is done by wrapping the text to multiple lines; otherwise, the string is truncated and an ellipsis character is added to indicate the missing text.

To determine the width of a text string before displaying it, use `getTextWidth()`.
