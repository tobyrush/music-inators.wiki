### Syntax

    this.myDocument

### Value

(object) A reference to the document object containing the current inator.

### Description

`myDocument` returns the document object representing the web page containing the inator. Developers should not change the value of this property, as it will prevent built-in functions from working correctly.

Access to this object may be useful for advanced functions. Inators should be completely self-contained, and should not interact with other elements on the page.