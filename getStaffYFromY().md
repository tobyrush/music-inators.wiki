### Syntax

    staffY = this.getStaffYFromY(staffIndex, y);

### Parameters

`staffIndex` (number) The index of the staff being located, as returned by `addStaff()`.

`y` (ph units) The vertical coordinate of the indicated location.

### Return value

`staffY` (number) The vertical position on the staff being located. A value of `0` indicates the center line of the staff, positive values indicate diatonic steps above the center line, and negative values indicate diatonic steps below the center line.

### Description

Returns the vertical coordinate, expressed as a number of staff positions from the center line, of the location indicated by `y`, on the staff indicated by `staffIndex`. This is useful for determining where on a staff the user has clicked.