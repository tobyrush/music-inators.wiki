### Syntax

    this.getNoteAtInterval(baseNote, interval);

### Parameters

`baseNote` (noteObject) The starting note from which the interval will be measured, expressed as a noteObject.

`interval` (intervalObject) The interval to measure from `baseNote`, expressed as an intervalObject.

### Return value

`noteObject` (noteObject) An object representing the resulting note, expressed as a noteObject.

### Description

Returns the note which is `interval` away from `baseNote`. Note that the direction of the interval can be indicated using `interval.ascending`.