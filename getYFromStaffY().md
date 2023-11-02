### Syntax

    y = this.getYFromStaffY(staffIndex, staffY);

### Parameters

`staffIndex` (number) The index of the staff being located, as returned by `addStaff()`.

`staffY` (number) The vertical staff position where the notehead will be placed. A value of `0` indicates the center line of the staff, positive values indicate diatonic steps above the center line, and negative values indicate diatonic steps below the center line.

### Return value

`y` (ph units) The vertical coordinate of the indicated location.

### Description

Returns the vertical coordinate, expressed in percentage of inator height, of the location indicated by `staffY` on the staff indicated by `staffIndex`. This is useful for using other inator drawing tools to add custom markings to a staff.

If you wish to have other graphics appear behind the staff, place the pertinent drawing functions in the `draw()` function between the `this.clear();` and `super.draw();` statements.