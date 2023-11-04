### Syntax

    parameters = this.getParam(parameterName);

### Parameters

`parameterName` (string) The name of a `data-` parameter present in the inator's `<canvas>` tag.

### Return value

`parameters` (array) An array containing the values the `parameterName` parameter(s).

### Description

`getParam()` allows the inator to read custom parameters present in the inator's HTML `<canvas>` tag. This allows multiple instances of a single inator to be configured differently based on values included in each iteration's `<canvas>` tag.

Note that `parameterName` should not include the required `data-` prefix. Thus, an inator included in a page with the following HTML:

`<canvas role="application" class="clefviewer inator" data-clef="treble"></canvas>`

can access the data-clef parameter with the following code:

`this.whichClef = this.getParam('clef')[0];`

If the value of the parameter in the `<canvas>` tag is a simple value, `parameters` will be an array containing only that item. If the `<canvas>` tag's parameter is itself an array, `parameters` will contain the array as shown below.

    <canvas role="application" class="settheory inator" data-set="[0,3,7]"></canvas>
    
    setLength = this.getParam('set').length; // setLength = 3

If the parameter specified by `parameterName` is not present in the `<canvas>` tag, `parameters` will be an empty array.