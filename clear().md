### Syntax

    this.clear([useNotationBackground]);

### Parameters

`useNotationBackground` (boolean) Whether or not to use the notation background color to clear the canvas. This parameter is optional; if omitted, it defaults to `false`.

### Return value

This function does not return a value.

### Description

`clear()` clears the canvas by drawing a white rectangle — or, if the browser is set to dark mode, a dark charcoal rectangle — which is the size of the entire inator canvas. If `true` is passed as the `useNotationBackground` parameter, the standard notation background color will be used to clear the canvas.

This function is normally called at the beginning of the inator's `draw()` function to reset the canvas before refreshing the graphic interface.