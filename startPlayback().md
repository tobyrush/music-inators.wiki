### Syntax

    this.startPlayback(playerNum, [startTime], [duration]);

### Parameters

`playerNum` (number) The index of the audio player to control, as returned by `addPlayer()`.

`start` (number, optional) An offset from the beginning of the audio track to begin playback, expressed in seconds. This parameter is optional; if omitted, it defaults to `0`, causing playback to start at the beginning of the audio track.

`duration` (number, optional) The number of seconds that playback will continue before stopping. This parameter is optional; if omitted, it defaults to the length of the audio track minus any offset indicated by the `start` parameter, causing playback to continue until the end of the audio track.

### Return value

This function does not return a value.

### Description

This function starts playback for an audio player, which will play the audio file passed by `addPlayer()`. If the `start` and `duration` parameters are omitted, the complete audio track will be played and then playback will stop. To play the audio as a loop, use `loopPlayback()`.

This function must be called as a result of a direct user interaction, such as a mouse click or key press. If called from a function that did not proceed from a direct user event, a warning will be reported to the console and audio will not play.