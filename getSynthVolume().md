### Syntax

    volume = this.getSynthVolume(synthNum);

### Parameters

`synthNum` (number) The index of the synthesizer in question, as returned by `addSynth()`.

### Return value

`volume` (number) The current volume level of the synthesizer, where `0` is silence and `100` is full volume.

### Description

This function returns the volume of the synthesizer referred by `synthNum`, expressed as a number between `0`, representing silence, and `100`, representing full volume.

This value represents only the volume of the indicated synthesizer in relation to other sound sources; it does not reflect the user's system volume setting or any other elements in the inator or on the page.