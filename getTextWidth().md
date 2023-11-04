### Syntax

    pwValue = this.getTextWidth(textString, size, [style], [fontName]);

### Parameters

`textString` (string) The text to measure.

`size` (ph units) The vertical height of the text to be measured.

`style` (string, optional) The style of the text to be measured. Any CSS font-style, font-weight or font-decoration specifiers may be used, such as `"bold"` or `"italic"`. This parameter is optional; if omitted, it defaults to `"normal"`.

`fontName` (string, optional) The name of the typeface to use for the text string. This parameter is optional; if omitted, it defaults to `"sans-serif"`.

### Return value

`pwValue` (pw units) The width of the passed string, given the size, style and font indicated, given as a percentage of the inator's width.

### Description

`getTextWidth()` returns the width of a string using given size, style and font, without actually drawing the text on the canvas.