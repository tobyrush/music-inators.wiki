### Syntax

    success = this.initializeMIDI(noteOnCallback, noteOffCallback, [successCallback]);

### Parameters

`noteOnCallback` (function) A function which will be called when a MIDI "note on" event is detected. The function is passed two parameters: `midiNote`, an integer between 0 and 127 representing the MIDI value of the note pressed, and `velocity`, an integer between 0 and 127 representing the intensity with which the key was pressed.

`noteOffCallback` (function) A function which will be called when a MIDI "note off" event is detected. The function is passed one parameter: `midiNote`, an integer between 0 and 127 representing the MIDI value of the note released.

`successCallback` (function) A function which, if included, will be called once an attached MIDI system is detected. The function is passed one parameter: `connectionSuccess`, a boolean value indicating whether or not the MIDI system is available for use. This parameter is optional; if omitted, no callback will be made.

### Return value

`success` (boolean) Whether or not the browser supports MIDI functionality.

### Description

This function connects to the computer's connected MIDI system, if present, and creates event handlers to respond to MIDI note events. This interface reports note events from any connected device, and does not specify which device is being used. Only "note on" and "note off" events are reported; other events, like program changes, pitchwheel changes or aftertouch messages, are ignored.

On browsers which do not support MIDI functionality, this function returns `false` but does not cause errors; MIDI events will simply be ignored.