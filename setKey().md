### Syntax

    this.setKey(staffIndex, keySignature);

### Parameters

`staffIndex` (number) The index of the staff to be modified, as returned by `addStaff()`.

`keySignature` (number) An integer indicating the key signature to display on the given staff. Positive numbers indicate numbers of sharps and negative numbers indicate numbers of flats.

### Return value

This function does not return a value.

### Description

Sets the given staff to the key signature indicated by `keySignature`. If `keySignature` is `0`, a key signature of no sharps and flats is used. If `keySignature` is positive, it indicates the number of sharps in the key signature; if it is negative, it indicates the number of flats.