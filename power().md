### Syntax

    powerIsOn = this.power();

### Parameters

This function does not take any parameters.

### Return value

`powerIsOn` (boolean) Whether or not Inator Power is currently on.

### Description

Returns true if Inator Power is currently on. Inator Power can be turned on or off by the user using a Power Button, programmatically using `setPower()`, or automatically using `autoPowerOn`. Inator Power has no effect other than showing status in Power Buttons, but can be used to give the user control over processor-intensive activities such as audio and animation.
