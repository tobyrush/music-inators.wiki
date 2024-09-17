### Syntax

    this.noteToFreq(note, [a4]);

### Parameters

`note` (noteObject) The note for which to return the frequency, passed as a noteObject.

`a4` (number) The frequency of A4 in Hertz. This parameter is optional; if omitted, it defaults to 440.

### Return value

`frequency` (number) A frequency value in Hertz which corresponds to the passed note value.

### Description

Converts the passed note value to the pitch's frequency in Hertz in a 12-TET system based a frequency of A4 passed in the `a4` parameter.