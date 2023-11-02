### Syntax

    noteheadWidth = this.addMIDINote(staffIndex, staffX, midiNote, useSharps, noteType, [numberOfDots], [stemDirection], [noteColor], [accidentalOffset]);

### Parameters

`staffIndex` (number) The index of the staff to which the note will be added, as returned by `addStaff()`.

`staffX` (number) The horizontal position on the staff where the center of the note will be placed, measured from the left edge of the staff in units equal to the distance between two adjacent staff lines.

`midiNote` (number) An integer representing the pitch of the note to display in MIDI format, where C4 = 60.

`useSharps` (boolean) Whether or not to notate chromatic notes as sharped notes. If this parameter is `false`, chromatic notes will be notated as flatted notes.

`noteType` (string) The type of note to place. Supported values are `'doubleWhole'`, `'doubleWholeSquare'`, `'whole'`, `'half'`, `'halfStemless'`, `'quarter'`, `'quarterStemless'`, `'eighth'`, `'sixteenth'`, `'thirtySecond'`, `'sixtyFourth'`, `'oneHundredTwentyEighth'`, `'x'`, `'xStemless'`, `'triangle'` and `'triangleStemless'`.

`numberOfDots` (number) The number of dots to place after the note. This parameter is optional; if omitted, it defaults to `0`.

`accidental` (string) The type of accidental to place to the left of the note. Supported values are `'flat'`, `'doubleFlat'`, `'natural'`, `'sharp'`, `'natural'`, and an empty string, indicating no accidental. This parameter is optional; if omitted, it defaults to an empty string.

`stemDirection` (number, optional) An integer indicating the direction of the stem of the note. If this parameter is positive, the step will point upward, and if it is negative it will point downward. If the parameter is `0`, the stem will point the appropriate direction based on the location of the staff; upward for lower pitches and downward for higher pitches. This parameter is optional; if omitted, it defaults to `0`, indicating automatic stem placement based on location.

`noteColor` (string, optional) The color with which to display the note. This parameter is optional; if omitted, it defaults to `notationFigureColor`, the default notation color, which is normally black regardless of the user's dark mode setting.

`accidentalOffset` (number, optional) An additional horizontal offset to use when drawing any necessary accidental, expressed in units equal to the distance between two adjacent staff lines. This parameter is optional; if omitted, it defaults to `0`, placing the accidental at the standard distance from the notehead.

### Return value

`noteheadWidth` (number) The width of the note placed, expressed in units equivalent to the vertical distance between two adjacent staff lines.

### Description

Adds a note to the staff indicated by `midiNote`. The horizontal position is indicated by `staffX` in staff space units from the left edge of the staff, and the vertical position is indicated by `staffY` as diatonic steps above or below the center line of the staff. The parameter `noteType` indicates the type of note to be placed, and accidentals and dots can be added with the optional parameters `accidental` and `numberOfDots`. Stems and flags, if present, are added to the note in accordance with standard notational practice.