### Syntax

    staffIndex = this.addStaff(left, top, width, height, [clef], [keySignature], [visible], color);

### Parameters

`left` (pw units) The location of the left edge of the staff.

`top` (ph units) The location of the top edge of the staff.

`width` (pw units) The width of the staff.

`height` (pw units) The height of the staff.

`clef` (string) The type of clef to use. Supported values are `'treble'`, `'alto'`, `'tenor'`, `'bass'` and `'unpitched'`. Passing an empty string will produce a staff with no clef. This parameter is optional; if omitted, the default is an empty string.

`keySignature` (number) A number representing the number of accidentals to include in a standard key signature. A positive number will produce a sharp key signature, a negative number will produce a flat key signature, and `0` produces no key signature. This parameter is optional; if omitted, it defaults to `0`.

`visible` (boolean) Whether or not the staff is visible when the inator is loaded. This parameter is optional; if omitted, it defaults to `true`.

`color` (string) The color with which the staff will be drawn. This parameter is optional; if omitted, it defaults to `notationFigureColor`, the standard notation figure color, which should be black regardless of the user's current dark mode setting.

### Return value

`staffIndex` (number) An integer which is unique for all staves in the inator, used to specify the staff when using functions like `addNote()`.

### Description

Staves facilitate the addition of staff notation in an inator. To include staff notation in an inator, the `addStaff()` statement should be called to create the staff lines, clef and key signature, and the index number returned by the `addStaff()` should be passed to helper functions like `addNote()` to add further symbols to the staff. After using the `visible` parameter to indicate initial visibility, staves can be shown or hidden using the `showStaff()` and `hideStaff()` functions.

While staff notation is considered by many musicians to be a standard form of notation, developers should strive to counteract systemic bias and consider other notational systems, such as lead sheet notation, DAW piano roll notation, or braille music notation if and when appropriate.
