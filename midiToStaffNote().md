### Syntax

    noteObject = this.midiToStaffNote(midiValue, clef, useSharps);

### Parameters

`midiValue` (number) An integer representing pitch in MIDI format, where C4 = 60.

`clef` (string) A string indicating the clef of the staff on which the note would be placed. Supported values are `'treble'`, `'alto'`, `'tenor'`, `'bass'` and `'unpitched'`.

`useSharps` (boolean) If this value is true, chromatic notes will be rendered as sharped notes; otherwise, they will be rendered as flatted notes.

### Return value

`noteObject` (object) An object describing the resulting note with two properties:

* `noteObject.staffIndex` (number): an integer representing the note's staff index, where `0` is the middle line, positive integers are lines and spaces above the middle line, and negative integers are lines and spaces below the middle line. This value is suitable for passing as the `staffIndex` parameter in the `addNote()` function.
* `noteObject.accidental` (string): a string describing the accidental of the note, suitable for passing as the `accidental` parameter in the `addNote()` function.

### Description

Returns an object describing the staff placement of the indicated MIDI value on a staff with the specified clef. This function can be used in conjunction with `addNote()` to display MIDI values using musical staff notation.