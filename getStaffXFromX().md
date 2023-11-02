### Syntax

    staffX = this.getStaffXFromX(staffIndex, x);

### Parameters

`staffIndex` (number) The index of the staff being located, as returned by `addStaff()`.

`x` (pw units) The horizontal coordinate of the indicated location.

### Return value

`staffX` (number) The horizontal position on the staff being located, measured from the left edge of the staff in units equal to the distance between two adjacent staff lines.

### Description

Returns the horizontal coordinate, expressed in units equal to the distance between two adjacent staff lines, of the location indicated by `x`, on the staff indicated by `staffIndex`. This is useful for determining where on a staff the user has clicked.