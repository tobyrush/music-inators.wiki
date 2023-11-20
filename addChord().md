### Syntax

    this.addChord(staffIndex, staffX, notes, noteType, [numberOfDots], [stemDirection]);

### Parameters

`staffIndex` (number) The index of the staff to which the note will be added, as returned by `addStaff()`.

`staffX` (number) The horizontal position on the staff where the center of the note will be placed, measured from the left edge of the staff in units equal to the distance between two adjacent staff lines.

`notes` (object) An array of notes which make up the chord. Each item in the `notes` array is a three-item array in the following format: `[pitch, accidental, color]`. In this array:
* `pitch` is an integer representing a position on the staff where `0` is the center line, negative values are lower pitches and positive values are higher pitches;
* `accidental` is a string describing an accidental, where supported values are `'flat'`, `'doubleFlat'`, `'natural'`, `'sharp'`, `'natural'`, and an empty string, indicating no accidental; and
* `color` is a string representing the color of the note and any associated accidentals or dots.

`noteType` (string) The type of note to place. Supported values are `'doubleWhole'`, `'doubleWholeSquare'`, `'whole'`, `'half'`, `'halfStemless'`, `'quarter'`, `'quarterStemless'`, `'eighth'`, `'sixteenth'`, `'thirtySecond'`, `'sixtyFourth'`, `'oneHundredTwentyEighth'`, `'x'`, `'xStemless'`, `'triangle'` and `'triangleStemless'`.

`numberOfDots` (number) The number of dots to place after the note. This parameter is optional; if omitted, it defaults to `0`.

`stemDirection` (number, optional) An integer indicating the direction of the stem of the note. If this parameter is positive, the step will point upward, and if it is negative it will point downward. If the parameter is `0`, the stem will point the appropriate direction based on the location of the staff; upward for lower pitches and downward for higher pitches. This parameter is optional; if omitted, it defaults to `0`, indicating automatic stem placement based on location.

### Return value

This function does not return a value.

### Description

Adds a chord to the staff consisting of the notes described in the `notes` array. The horizontal position is indicated by `staffX` in staff space units from the left edge of the staff. The parameter `noteType` indicates the type of note to be placed, and dots can be added with the optional parameter `numberOfDots`. Stems and flags, if present, are added to the note in accordance with standard notational practice. Notes and accidentals are offset according to standard engraving practices.