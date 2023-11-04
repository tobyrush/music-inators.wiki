### Syntax

    noteName = this.midiToNoteName(midiValue);

### Parameters

`midiValue` (number) An integer representing pitch in MIDI format, where C4 = 60.

### Return value

`noteName` (string) A string containing the letter name description for the passed note.

### Description

Converts the passed MIDI note value to the note's name as a string, such as F or A sharp.