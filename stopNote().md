### Syntax

    this.stopNote(synthNum, note);

### Parameters

`synthNum` (number) The index of the synthesizer to be used, as returned by `addSynth()`.

`note` (number) The frequency in Hertz of the pitch to be stopped.

### Return value

This function does not return a value.

### Description

This function causes a synthesizer to stop playing the pitch at the frequency given in the `note` parameter. This is normally used in conjunction with `playNote()`. Using this function with a frequency that was not previously started with `playNote()` has no effect.

The `midiToFreq()` is useful for converting MIDI pitch values to frequencies for use in this function.