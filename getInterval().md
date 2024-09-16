### Syntax

    this.getInterval(firstNote, secondNote);

### Parameters

`firstNote` (noteObject) The starting note from which the interval will be measured, expressed as a noteObject.

`secondNote` (noteObject) The ending note to which the interval will be measured, expressed as a noteObject.

### Return value

`intervalObject` (intervalObject) The interval measurement between the two notes.

### Description

Returns the measurement of the interval distance between `firstNote` and `secondNote`. Note that the direction of the interval is indicated using `interval.ascending`.