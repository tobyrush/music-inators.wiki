### Syntax

    this.scheduleNote(synthNum, note, time, [duration]);

### Parameters

`synthNum` (number) The index of the synthesizer to be used, as returned by `addSynth()`.

`note` (number) The frequency in Hertz of the pitch to be played.

`time` (number) The number of seconds to delay playback of the note.

`duration` (number, optional) The duration, in seconds, that the note will be held before being released. This parameter is optional; if omitted, it defaults to 0, meaning that the note will be held until specifically stopped with `stopNote()`.

### Return value

This function does not return a value.

### Description

This function causes a synthesizer to begin playing the pitch at the frequency given in the `note` parameter after a delay of `time` seconds and hold it for the number of seconds passed in `duration`. If the `duration` parameter is `0` or omitted, the note will be held until the sampled audio is finished, or — if `addSynth()` was passed with no parameter — until the note is explicitly stopped using `stopNote()`.

The `midiToFreq()` function is useful for converting MIDI pitch values to frequencies for use in this function.

This function must be called as a result of a direct user interaction, such as a mouse click or key press. If called from a function that did not proceed from a direct user event, a warning will be reported to the console and audio will not play.