### Syntax

    this.releaseKeyboardKey(keyboardIndex, midiNote);

### Parameters

`keyboardIndex` (number) The index of the keyboard on which to press a key, as returned by `addKeyboard()`.

`midiNote` (number) The MIDI value of the note to be released.

### Return value

This function does not return a value.

### Description

Programmatically "releases" the key indicated by `midiNote` on the keyboard. Causes visual feedback on the keyboard as if the key were released by the pointer, and calls the function passed as `noteOffCallbackFunction` to `addKeyboard()`.
