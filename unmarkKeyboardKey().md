### Syntax

    this.unmarkKeyboardKey(keyboardIndex, midiNote);

### Parameters

`keyboardIndex` (number) The index of the keyboard on the key to be cleared, as returned by `addKeyboard()`.

`midiNote` (number) The MIDI value of the key to be cleared.

### Return value

This function does not return a value.

### Description

Removes the mark added by `markKeyboardKey()` to the key passed in `midiNote`.
