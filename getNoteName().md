### Syntax

    this.getNoteName(note, includeOctave, returnLongName);

### Parameters

`note` (noteObject) The note to be described, expressed as a noteObject.

`includeOctave` (boolean) Whether or not to include octave information in the name.

`returnLongName` (boolean) Whether or not to spell out accidentals.

### Return value

`noteName` (string) A human-readable representation of the note.

### Description

Returns the name of note as a human-readable string such as C# or A4. Passing `true` for `includeOctave` will return a value that includes octave information. Passing `true` for `returnLongName` will return a value that has accidentals spelled out instead of using symbols, suitable for passing to `setAriaStatus()`.