### Syntax

    hasAccidental = this.midiToAccidental(midiValue);

### Parameters

`midiValue` (number) An integer representing pitch in MIDI format, where C4 = 60.

### Return value

`hasAccidental` (boolean) Whether or not the passed pitch requires an accidental to portray in staff notation.

### Description

Returns a boolean value indicating that the passed note requires an accidental to portray in staff notation — in other words, a value of `true` indicates the note is a black note on the piano keyboard.
