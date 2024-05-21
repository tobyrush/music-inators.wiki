### Syntax

    staffHeight = this.getStaffHeight(staffIndex);

### Parameters

`staffIndex` (number) The index of the staff being located, as returned by `addStaff()`.

### Return value

`staffHeight` (ph units) The height of the staff indicated, given as a percentage of inator height.

### Description

Returns the height, expressed as a percentage of the inator's height, of the staff indicated by `staffIndex`. Note that this value is the vertical distance from the top staff line to the bottom staff line, and that musical symbols on the staff may extend or be placed outside of this area.