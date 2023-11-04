### Syntax

    octave = this.midiToNoteOctave(midiValue);

### Parameters

`midiValue` (number) An integer representing pitch in MIDI format, where C4 = 60.

### Return value

`octave` (number) The octave number of the passed note.

### Description

Returns the octave number of the passed note. This function can be used in conjunction with `midiToNoteName()` to determine the full note name of the passed value.