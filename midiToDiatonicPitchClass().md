### Syntax

    diatonicPitchClass = this.midiToDiatonicPitchClass(midiValue, [useSharps]);

### Parameters

`midiValue` (number) An integer representing pitch in MIDI format, where C4 = 60.

`useSharps` (boolean) Whether or not to consider chromatic notes as sharps. This parameter is optional; if omitted, this value defaults to `true`, meaning that chromatic notes will be interpreted as sharps.

### Return value

`diatonicPitchClass` (number) The diatonic pitch class of the passed note, disregarding any accidentals, where C = 0 and B = 7.

### Description

Returns the diatonic pitch class of the passed note, which is an integer where C = 0, D = 1, E = 2, and so on. Chromatic notes are interpreted based on the value of the `useSharps` parameter; for example, `midiToDiatonicPitchClass(63, true)` will return `1`, representing D♯, while `midiToDiatonicPitchClass(63, false)` will return `2`, representing E♭.
