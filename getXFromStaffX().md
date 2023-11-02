### Syntax

    x = this.getXFromStaffX(staffIndex, staffX);

### Parameters

`staffIndex` (number) The index of the staff being located, as returned by `addStaff()`.

`staffX` (number) The horizontal position on the staff being located, measured from the left edge of the staff in units equal to the distance between two adjacent staff lines.

### Return value

`x` (pw units) The horizontal coordinate of the indicated location.

### Description

Returns the horizontal coordinate, expressed in percentage of inator width, of the location indicated by `staffX` on the staff indicated by `staffIndex`. This is useful for using other inator drawing tools to add custom markings to a staff.

If you wish to have other graphics appear behind the staff, place the pertinent drawing functions in the `draw()` function between the `this.clear();` and `super.draw();` statements.