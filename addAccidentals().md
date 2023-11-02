### Syntax

    this.addAccidental(staffIndex, staffX, staffY, accidental, noteheadType);

### Parameters

`staffIndex` (number) The index of the staff to which the accidental will be added, as returned by `addStaff()`.

`staffX` (number) The horizontal position on the staff where the center of the corresponding notehead is located, measured from the left edge of the staff in units equal to the distance between two adjacent staff lines.

`staffY` (number) The vertical staff position where the corresponding notehead would be located. A value of `0` indicates the center line of the staff, positive values indicate diatonic steps above the center line, and negative values indicate diatonic steps below the center line.

`accidental` (string) The type of accidental to place to the left of the note. Supported values are `'flat'`, `'doubleFlat'`, `'natural'`, `'sharp'` and `'natural'`.

`noteheadType` (string) The type of notehead which the accidental is affecting. Supported values are `'doubleWhole'`, `'doubleWholeSquare'`, `'whole'`, `'half'`, `'black'`, `'x'` and `'triangle'`.

### Return value

This function does not return a value.

### Description

Adds an accidental symbol to the staff indicated by `staffIndex`. Note that this does not add a note or notehead to the staff, but the accidental is measured against the location of a hypothetical notehead. The horizontal position of this notehead is indicated by `staffX` in staff space units from the left edge of the staff, and the vertical position is indicated by `staffY` as diatonic steps above or below the center line of the staff. The parameter `noteheadType` indicates the type of notehead to be measured against, since noteheads have varying widths which affect the location of the accidental.

To add a note with an accidental to a staff, it is generally more convenient to use `addNote()` with a non-empty `accidental` parameter.