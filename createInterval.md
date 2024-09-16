### Syntax

    this.createInterval(distance, inflection, [ascending]);

### Parameters

`distance` (number) The diatonic distance of the interval to create, where `1` is a unison, `2` is a second, and so on. Compound intervals can be created by using values higher than `8`.

`inflection` (number) The inflection of the interval to create, where `0` is perfect, `1` is major, `-1` is minor, `2` is augmented, and `-2` is diminished.

`ascending` (boolean) The direction of the interval, where `true is ascending and `false` is descending. This parameter is optional; if omitted, it defaults to `true`.

### Return value

`intervalObject` (object) An object representing the interval with the passed values, suitable for passing to functions like `getNoteAtInterval()`.

### Description

Returns an interval object, suitable for passing to functions like `getNoteAtInterval()`. If nonsensical values are passed, such as a distance of `0`, or parameters denoting an impossible interval like a major fourth or perfect third, the function returns `undefined`. If a negative value is passed for distance, an interval will be created with the opposite ascending value.