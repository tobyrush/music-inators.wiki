### Syntax

    pwValue = this.scaleYToX(phValue);

### Parameters

`phValue` (ph units) A measurement expressed as a percentage of inator height.

### Return value

`pwValue` (pw units) The passed measurement, expressed as a percentage of inator width.

### Description

`scaleYToX()` converts a measurement expressed as a percentage of inator height into a value expressed as a percentage of inator width.

As a means of ensuring responsive design, inator drawing functions use a coordinate system based on pw units and ph units, which are percentages of width and height, respectively. In most cases, however, these units are different, so that a quadrilateral with corners at (0,0) and (5,5) will not be a square, but a rectangle with the same proportions as the inator's canvas.

`scaleXToY()` and `scaleYToX()` provide a simple way to convert between the horizontal units and vertical units, so the following code will draw an actual square in the upper left-hand corner of the inator:

`this.fillRect(0, 0, 5, this.scaleXToY(5), this.blue);`