### Syntax

    this.setAriaLabel(labelString);

### Parameters

`labelString` (string) A description of the inator.

### Return value

This function does not return a value.

### Description

`setAriaLabel()` populates the `aria-label` parameter of the inator's `<canvas>` tag, providing a description of the inator for users who rely on utilities such as screenreaders to access the inator. This function must be called once in the inator's constructor function to provide a description of the inator's functionality, along with instructions for accessing the inator using keyboard shortcuts. This function should not be used to provide status updates or context-sensitive directions; `setAriaStatus()`, for which accessibility software announces changes to the user, should be used instead.