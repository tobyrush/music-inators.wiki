### Syntax

    playerNum = this.addPlayer(pathname);

### Parameters

`pathname` (string) The URL for an audio file in MP3 or FLAC format.

### Return value

(number) An index which refers to the newly player object, which can be passed to `startPlayback()`, `loopPlayback()` and `stopPlayback()` to operate the audio player.

### Description

This function creates a single audio player object which can be controlled by calling `startPlayback()`, `loopPlayback()` and `stopPlayback()`. Supported file formats vary from browser to browser; to maximize compatibility, developers should use MP3 files for most sounds and FLAC files for more complex audio configurations.
