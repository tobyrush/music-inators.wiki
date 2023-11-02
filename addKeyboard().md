### Syntax

    keyboardIndex = this.addKeyboard(left, top, width, height, startingNote, enabled, noteOnCallbackFunction, noteOffCallbackFunction, [numWhiteKeys], [isPolyphonic], [showFeedback]);

### Parameters

`left` (pw units) The location of the left edge of the keyboard.

`top` (ph units) The location of the top edge of the keyboard.

`width` (pw units) The width of the keyboard. The keyboard will be drawn so that the given area is filled with properly proportioned keys. If a value larger than zero is passed for `numWhiteKeys`, this parameter will be ignored.

`height` (pw units) The height of the keyboard. The keyboard will be drawn so that the given area is filled with properly proportioned keys.

`startingNote` (number) The MIDI value for the note at the left end of the keyboard.

`enabled` (boolean) Whether or not the keyboard is enabled initially. When disabled, the keyboard appears grayed out and will not respond to user interaction.

`noteOnCallbackFunction` (function) A function that is called when a key is pressed by the user. The function is passed one parameter, `midiNote`, which represents the MIDI value of the note pressed. Note that in callback functions, the value of `this` will refer to the inator object.

`noteOffCallbackFunction` (function) A function that is called when a key is released by the user. The function is passed one parameter, `midiNote`, which represents the MIDI value of the note released, but because the keyboard is monophonic, it can be assumed that the note being released is the one which was most recently pressed. Note that in callback functions, the value of `this` will refer to the inator object.

`numWhiteKeys` (number) The number of white keys to include in the keyboard. This parameter is optional; if a positive nonzero value is passed, it supersedes the value passed in `width`. If omitted, it defaults to 0, and the `width` value will be observed.

`isPolyphonic` (boolean) Whether or not the keyboard should allow multiple notes to be pressed at once. This parameter is optional; if omitted, it defaults to `false`.

`showFeedback` (boolean) Whether or not the keys of the keyboard will highlight when pressed. This parameter is optional; if omitted, it defaults to `true`.

### Return value

`keyboardIndex` (number) An integer which is unique for all keyboards in the inator, used to specify the keyboard when using functions like `enableKeyboard()`.

### Description

Keyboards provide an interface for users to play notes using the mouse. When clicked, each key changes color to provide visual feedback, and the keyboard supports glissandos played by dragging the mouse over the keys.

If `startingNote` corresponds to a black key, the keyboard's lowest note will be the next higher white key, which will not contain a left-side notch, similar to A0 on most piano keyboards.

Keyboards can be disabled or enabled using the `disableKeyboard()` and `enableKeyboard()` functions, and keys can be pressed and released programmatically using `pressKeyboardKey()` and `releaseKeyboardKey()` functions, all of which require the `keyboardIndex` value returned by the initialization statement.

The `midiToFreq()` function is useful for converting the `midiNote` passed to the callback functions into a frequency value for use with synthesizer functions.
