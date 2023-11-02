Sliders allow the user to select from a range of values by moving a knob along a path, similar to faders on audio mixers.

## addSlider

### Syntax

    sliderIndex = this.addSlider(left, top, width, height, initialValue, enabled, callbackFunction);

### Parameters

`left` (pw units) The location of the left edge of the slider.

`top` (ph units) The location of the top edge of the slider.

`width` (pw units) The width of the slider area. If width is larger than height, the slider will be oriented horizontally and centered vertically in the control's height.

`height` (pw units) The height of the slider area. If height is larger than width, the slider will be oriented vertically and centered horizontally in the control's width.

`initialValue` (number) The initial setting of the slider. The value should be between 0 and 100, inclusive. 0 represents the leftmost position for horizontally-oriented sliders and the bottommost position for vertically-oriented sliders.

`enabled` (boolean) Whether or not the slider is enabled initially. When disabled, the slider appears grayed out and will not respond to user interaction.

`callbackFunction` (function) A function that is called when the slider's value is changed, either through direct user interaction or programmatically with `setSlider`. The function is passed one parameter, value, a number from 0 to 100 that reflect's the slider's new position. Note that in callback functions, the value of `this` will refer to the inator object.

### Return value

`sliderIndex` (number) An integer which is unique for all sliders in the inator, used to specify the slider when using functions like `setSlider()`.

### Description

Sliders provide a means for users to adjust values across a scale. All sliders return values of 0 to 100; the callback function can scale or transpose this value to meet the current needs. If it is important for the user to be aware of the numeric value of the slider, the calculated value, rounded appropriately, should be displayed as text near the slider.

Sliders set, disabled or enabled programmatically using the functions `setSlider()`, `disableSlider()` and `enableSlider()`, respectively.

For a simpler, more compact slider, use `addSmallSlider()`.

### Accessibility

Because sliders are graphic controls, keyboard shortcuts should be provided to set sliders to specific values. In most cases, this can be done by selecting a range of representative values such as quartiles or deciles, assigning a key to each, and setting the values using `setSlider()`. Feedback should be given using `setAriaStatus()`; for example, "volume set to twenty percent."

***
