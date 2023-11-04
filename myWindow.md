### Syntax

    this.myDocument

### Value

(object) A reference to the window object containing the current inator.

### Description

`myWindow` returns the window object representing the browser window containing the inator. Developers should not change the value of this property, as it will prevent built-in functions from working correctly.

Access to this object may be useful for advanced functions, such as detecting when the mouse has left or re-entered the inator's canvas. Inators should otherwise be completely self-contained, and should not interact with the browser window or other elements on the page.