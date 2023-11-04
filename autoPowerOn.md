### Syntax

    powerIsAutomatic = this.setPower;

### Value

(boolean) Whether or not Inator Power will be managed automatically.

### Description

Inator Power can be managed directly by the user using a Power Button, programmatically using `setPower()`, or automatically using `autoPowerOn`. When Inator Power is managed automatically, Inator Power is off when the page loads, turned on when the Inator is scrolled into view, and turned off when the Inator is scrolled out of view. If the Inator is visible in the viewport when the page loads, power is automatically turned on.