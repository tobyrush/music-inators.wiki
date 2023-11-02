### Syntax

    this.markKeyboardKey(keyboardIndex, midiNote, markColor);

### Parameters

`keyboardIndex` (number) The index of the keyboard on the key to be marked, as returned by `addKeyboard()`.

`midiNote` (number) The MIDI value of the key to be marked.

`fillColor` (string) The color, as a hexadecimal RGB string, with which the key will be marked.

### Return value

This function does not return a value.

### Description

Marks the given key with the small circle filled with the color passed as `markColor`.
