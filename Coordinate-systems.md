# Coordinate systems

In order to facilitate responsive web design, Music-inators use measurements for location and size that are relative to the size of the inator's canvas. In general:

* Horizontal measurements, including X coordinates and object widths, are expressed as a percentage of the inator canvas' **width**.
* Vertical measurements, including Y coordinates, object heights and font sizes, are expressed as a percentage of the inator canvas' **height**.
* Measurements which are not specifically horizontal or vertical, such as circle radii or line lengths, are expressed as a percentage of the inator canvas' **width**.

Thus, a vertical line drawn down the center of an inator would be expressed using (x,y) coordinates as starting at (50,0) and ending at 50,100).

Because of this, inators should be designed to have a definite and unchanging proportion of width to height. The recommended way to ensure this is to specify the canvas' width and height using the `vw` unit, which is based on the viewport's width. This can be done with the `style` HTML parameter as shown below, or in a separate CSS definition:

    <canvas id="myinator" style="width: 70vw; height: 40vw">

## Converting units

The following functions convert units between percentages and actual pixel values and back:

    this.x(50); // returns the pixel value of 50% of inator width
    this.y(25); // returns the pixel value of 25% of inator height
    this.unX(100); // returns the percentage of inator width that corresponds to 100 pixels
    this.unY(10); // returns the percentage of inator height that corresponds to 10 pixels

The following functions convert width percentages to height percentages and vice versa:

    this.scaleXToY(60); // returns a vertical measurement that matches 60% of inator width;
    this.scaleYToX(30); // returns a horizontal measurement that matches 30% of inator height;

As an example, the following code draws a perfect square:

    // draw a square with the top left at (10,10) where each side measures 10% of inator's width
    this.drawRect(10, 10, 10, this.scaleXToY(10), 0.5);

(While this demonstrates the conversion functions, this can be more easily done with `this.drawSquare()`.)
