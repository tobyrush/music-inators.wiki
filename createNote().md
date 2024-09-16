### Syntax

    this.createNote(diatonicPitch, accidental, octave);

### Parameters

`diatonicPitch` (number) The diatonic pitch class of the note to create, where `0` is C, `1` is D, and so on up to `6` which is B.

`accidental ` (number) The accidental of the note to create, where `0` is natural, `1` is sharp, `-1` is flat, `2` is double sharp, and so on.

`octave` (number) The octave of the note to create, where `4` is the octave from middle C up to the B in the middle of the treble clef staff.

### Return value

`noteObject` (object) An object representing the note with the passed values, suitable for passing to functions like `getInterval()` and `getNoteAtInterval()`.

### Description

Returns a note object, suitable for passing to functions like `getInterval()` and `getNoteAtInterval()`.