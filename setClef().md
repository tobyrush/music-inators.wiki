### Syntax

    this.setClef(staffIndex, clef);

### Parameters

`staffIndex` (number) The index of the staff to be modified, as returned by `addStaff()`.

`clef` (string) The clef to be used on the staff. Supported values are `'treble'`, `'alto'`, `'tenor'`, `'bass'` and `'unpitched'`. Passing an empty string will produce a staff with no clef.

### Return value

This function does not return a value.

### Description

Sets the given staff to the clef indicated by `clef`.