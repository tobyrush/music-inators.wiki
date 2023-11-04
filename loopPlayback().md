### Syntax

    this.loopPlayback(playerNum, [startTime], [endTime]);

### Parameters

`playerNum` (number) The index of the audio player to control, as returned by `addPlayer()`.

`startTime` (number, optional) An offset from the beginning of the audio track specifying the beginning of the looped section of audio, expressed in seconds. This parameter is optional; if omitted, it defaults to `0`, setting the beginning of the loop to the beginning of the audio track.

`endTime` (number, optional) An offset from the beginning of the audio track indicating the end of the looped section of audio, expressed in seconds. This parameter is optional; if omitted, it defaults to the end of the audio track.

### Return value

This function does not return a value.

### Description

This function plays a segment of an audio player's audio file indicated by the `startTime` and `endTime` parameters, and will cause the playback to loop until stopped by `stopPlayback()`. If the `startTime` and `endTime` parameters are omitted, the complete audio track will be played. To play the audio without looping, use `startPlayback()`.

This function must be called as a result of a direct user interaction, such as a mouse click or key press. If called from a function that did not proceed from a direct user event, a warning will be reported to the console and audio will not play.