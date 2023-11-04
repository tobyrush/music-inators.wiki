### Syntax

    this.setPlayerVolume(playerNum, volume);

### Parameters

`playerNum` (number) The index of the audio player in question, as returned by `addPlayer()`.

`volume` (number) The volume level to set, where `0` is silence and `100` is full volume.

### Return value

This function does not return a value.

### Description

This function sets the volume of the audio player referred by `playerNum` to the volume level specified by `volume`, which is expressed as a number between `0`, representing silence, and `100`, representing full volume.

This setting controls only the volume of the indicated audio player in relation to other sound sources; it does not reflect the user's system volume setting or any other elements in the inator or on the page.