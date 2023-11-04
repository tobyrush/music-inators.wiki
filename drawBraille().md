### Syntax

    width = this.drawBraille(x, y, textString, height, [color], [backgroundColor], [smallDots]);

### Parameters

`x` (pw units) The horizontal coordinate for the upper left corner of the braille sequence.

`y` (ph units) The vertical coordinate for the upper left corner of the braille sequence.

`textString` (string) The braille ASCII text to be displayed.

`height` (ph units) The vertical height of the braille sequence.

`color` (string, optional) The color of the text. This parameter is optional; if omitted, it defaults to black.

`backgroundColor` (string, optional) The color of the text background. If this parameter is an empty string, no background will be drawn. This parameter is optional; if omitted, it defaults to an empty string.

`smallDots` (boolean, optional) Whether or not to use small dots to represent unused positions in each braille character. This parameter is optional; if omitted, it defaults to `false`.

### Return value

`width` (pw units) The width of the string when displayed in the inator.

### Description

Draws the braille ASCII string `textString` at (`x`,`y`) at height `height`. Optional parameters allow specification of color, background color, and whether or not small dots should be used to fill out individual braille characters.

Note that `textString` is a braille ASCII string; this function does not translate text into Grade 1 or Grade 2 braille. Of course, displaying braille on-screen has no value to users with visual impairments; the function is provided as a means of displaying braille notation to sighted users. To help make inators accessible to users with visual impairments, use `setAriaLabel()` and `setAriaStatus()`.