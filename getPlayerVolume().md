### Syntax

    volume = this.getPlayerVolume(playerNum);

### Parameters

`playerNum` (number) The index of the audio player in question, as returned by `addPlayer()`.

### Return value

`volume` (number) The current volume level of the audio player, where `0` is silence and `100` is full volume.

### Description

This function returns the volume of the audio player referred by `playerNum`, expressed as a number between `0`, representing silence, and `100`, representing full volume.

This value represents only the volume of the indicated audio player in relation to other sound sources; it does not reflect the user's system volume setting or any other elements in the inator or on the page.