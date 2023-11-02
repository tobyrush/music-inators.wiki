### Syntax

    this.addStem(staffIndex, staffX, staffY, noteheadType, numberOfFlags);

### Parameters

`staffIndex` (number) The index of the staff to which the stem will be added, as returned by `addStaff()`.

`staffX` (number) The horizontal position on the staff where the center edge of the corresponding notehead is located, measured from the left edge of the staff in units equal to the distance between two adjacent staff lines.

`staffY` (number) The vertical staff position where the corresponding notehead would be located. A value of `0` indicates the center line of the staff, positive values indicate diatonic steps above the center line, and negative values indicate diatonic steps below the center line.

`noteheadType` (string) The type of notehead which the stem is to be added. Supported values are `'doubleWhole'`, `'doubleWholeSquare'`, `'whole'`, `'half'`, `'black'`, `'x'` and `'triangle'`.

`numberOfFlags` (number) The number of flags to be added to the stem. This value must be a positive integer between `0` and `8`.

### Return value

This function does not return a value.

### Description

Adds a stem to the staff indicated by `staffIndex`. Note that this does not add a notehead to the staff, but the stem is measured against the location of a hypothetical notehead. The horizontal position of this notehead is indicated by `staffX` in staff space units from the left edge of the staff, and the vertical position is indicated by `staffY` as diatonic steps above or below the center line of the staff. The direction of the stem and flags follow standard notational practice based on the vertical position of the note. The parameter `noteheadType` indicates the type of notehead to be measured against, since noteheads have varying widths which affect the location of the stem.

To add a note with or without a stem to a staff, it is generally more convenient to use `addNote()` and indicate note type with the `noteType` parameter.