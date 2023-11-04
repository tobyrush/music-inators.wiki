### Syntax

    this.setSynthVolume(synthNum, volume);

### Parameters

`synthNum` (number) The index of the synthesizer in question, as returned by `addSynth()`.

`volume` (number) The volume level to set, where `0` is silence and `100` is full volume.

### Return value

This function does not return a value.

### Description

This function sets the volume of the synthesizer referred by `synthNum` to the volume level specified by `volume`, which is expressed as a number between `0`, representing silence, and `100`, representing full volume.

This setting controls only the volume of the indicated synthesizer in relation to other sound sources; it does not affect the user's system volume setting or any other elements in the inator or on the page.