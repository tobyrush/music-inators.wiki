### Syntax

    this.addNotehead(staffIndex, staffX, staffY, noteheadType, [offset]);

### Parameters

`staffIndex` (number) The index of the staff to which the notepad will be added, as returned by `addStaff()`.

`staffX` (number) The horizontal position on the staff where the center of the notehead will be placed, measured from the left edge of the staff in units equal to the distance between two adjacent staff lines.

`staffY` (number) (number) The vertical staff position where the notehead will be placed. A value of `0` indicates the center line of the staff, positive values indicate diatonic steps above the center line, and negative values indicate diatonic steps below the center line.

`noteheadType` (string) The type of notehead to be added. Supported values are `'doubleWhole'`, `'doubleWholeSquare'`, `'whole'`, `'half'`, `'black'`, `'x'` and `'triangle'`.

`offset` (number) The horizontal offset of the notehead from the center line, given in units of notehead width. This parameter is optional; if omitted, it defaults to `0`.

### Return value

This function does not return a value.

### Description

Adds a notehead of type noteheadType to the staff indicated by `staffIndex`. The horizontal position is indicated by `staffX` in staff space units from the left edge of the staff, and the vertical position is indicated by `staffY` as diatonic steps above or below the center line of the staff. The parameter `offset` indicates how much, if any, to adjust the notehead to the left or right, which is useful for notating chords containing seconds.

Note that `'quarterStemless'` and `'halfStemless'` can be passed in the noteType parameter of `addNote()` as a more convenient method of adding noteheads to the staff.