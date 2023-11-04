### Syntax

    this.plotFunction(plotData, left, top, width, height, [startX], [endX], [yScale], [axisLineWidth], [axisInFront]);

### Parameters

`plotData` (array) An array which provides the functions to be plotted, along with the color and width of the plotlines, expressed in the following format:

    [[function1, color1, lineWidth1],
      [function2, color2, lineWidth2],
      ...,
      [functionN, colorN, lineWidthN],
    ]

...where `functionN` is a function that returns a Y value for a passed X value, `colorN` is a string which specifies the color for the plotline, and `lineWidth` is a number in pw units that specifies the line width of the plotline. `colorN` and `lineWidth` are optional; if omitted, their values will be `red` and `0.2`, respectively.

`left` (pw units) The horizontal coordinate of the upper left corner of the graph.

`top` (ph units) The vertical coordinate of the upper left corner of the graph.

`width` (pw units) The width of the graph.

`height` (ph units) The height of the graph.

`startX` (number, optional) The X value, in degrees, to be set as the left edge of the graph. This parameter is optional; if omitted, the graph will start at X = 0.

`endX` (number, optional) The X value, in degrees, to be set as the right edge of the graph. This parameter is optional; if omitted, the graph will end at X = 360.

`yScale` (number, optional) The value for Y to be set as the as the top edge of the graph; yScale * (-1) will be set as the bottom edge of the graph. This parameter is optional; if omitted, the graph will span from Y = 1 to Y = -1.

`axisLineWidth` (pw unit, optional) The line width of the X and Y axis in the graph. This parameter is optional; if omitted, it defaults to `0.2`.

`axisInFront` (boolean, optional) Whether or not the axes should be drawn in front of the plotlines. This parameter is optional; if omitted, it defaults to `true`.

### Return value

This function does not return a value.

### Description

Draws a graph at (`x`,`y`) that is `width` wide and `height` tall which shows the functions passed in `plotData`. Optional parameters allow specification of plotline color and width, span of X values, scale of Y values, and appearance of the axes.

Each item in the `plotData` array is itself an array, which can take any of the following forms:

`[function]`

`[function, color]`

`[function, color, lineWidth]`

In each case, `function` is a JavaScript function that is passed one parameter, `x`, and which should return a number that will be interpreted as the corresponding `y` value. The optional parameters `color` and `lineWidth` specify the appearance of the plotline.

The limits of the graph are specified with the parameters `startX`, `endX` and `yScale`. The X axis is always drawn centered between the top and bottom of the graph, the Y axis will be drawn at X = 0, which depends on the `startX` and `endX` parameters.