### Syntax

    this.pressKeyboardKey(keyboardIndex, midiNote);

### Parameters

`keyboardIndex` (number) The index of the keyboard on which to press a key, as returned by `addKeyboard()`.

`midiNote` (ph units) The location of the top edge of the slider.

`width` (number) The MIDI value of the note to be pressed.

### Return value

This function does not return a value.

### Description

Programmatically "presses" the key indicated by `midiNote` on the keyboard. Causes visual feedback on the keyboard as if the key were pressed by the pointer, and calls the function passed as `noteOnCallbackFunction` to `addKeyboard()`.
