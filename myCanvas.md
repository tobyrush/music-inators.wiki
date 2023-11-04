### Syntax

    this.myCanvas

### Value

(object) A reference to the HTML canvas element used by the inator.

### Description

`myCanvas` returns the actual HTML canvas object used by the inator. Developers should not change the value of this property, as it will prevent built-in functions from working correctly.

Access to this object may be useful for advanced functions. To draw on the canvas, developers should use the built-in drawing functions provided by the `Inator` parent class, rather than accessing this object directly.