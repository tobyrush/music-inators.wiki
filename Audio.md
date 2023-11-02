Because they are specifically designed to facilitate adding musical elements to web pages, Music-inators include functions to simplify adding and controlling audio elements. Two standard elements are supported: **players**, which can play an associated audio file, and **synths**, which act as instruments which can be played by turning individual notes on and off.

## Players

The `addPlayer()` function can be used to create a player, a virtual object which can play a single audio file referenced by a URL passed as the function's parameter. For example, the following statement, placed in the inator's constructor, will create a player for an audio file named `example.mp3` stored in a folder named `audio`:

`this.musicPlayer = this.addPlayer('audio/example.mp3');

In this example, the variable `musicPlayer` stores a reference to this player, which is required by functions that control the player. The following code sets the player's volume to 50% and starts playback from the beginning of the audio:

    this.setPlayerVolume(this.musicPlayer, 50);
    this.startPlayback(this.musicPlayer, 0);

Other available functions for controlling players include `loopPlayback()`, `stopPlayback()` and `getPlayerVolume()`. Players can play any format of audio supported by the browser; to maximize compatibility, developers are encouraged to use MP3 and FLAC, which have wide support.

## Synths

The `addSynth()` function creates a virtual synthesizer object which can be controlled by starting and stopping individual notes. The following statement, placed in the inator's constructor, creates a synth object that will produce a sampled piano sound:

`this.pianoSynth = this.addSynth('piano');`

Music-inators provides samples for twenty different instruments, including `harp`, `guitar-acoustic`, `guitar-electric`, `violin`, `organ`, and others. If `addSynth()` is called with an empty string or no parameter, the synth produces a synthesized sine wave tone; see "Advanced Audio" below for information about manipulating timbre, envelope and other characteristics of this object.

In the example above, the variable `pianoSynth` stores a reference to the synth, which is required by functions that control it. The following lines set the synth's volume to 75% and then plays an F4 for half of a second:

    this.setSynthVolume(this.pianoSynth, 75);
    this.playNote(this.pianoSynth, 349.23, 0.5);  // F4 is 349.23 Hz

If the final parameter of `playNote()` is omitted, the note starts and plays until explicitly turned off with `stopNote()`. Synths are polyphonic; the number of simultaneous voices is limited to the browser's allocated memory.

Developers can use `midiToFreq()` to convert MIDI pitch values to the frequency values required by `addSynth()`.

## Audio Initialization

As a way of protecting the user's experience, modern web browsers do not allow audio playback without a direct user interaction, such as a mouse click or a keyboard press. Because of this, audio functions which create sound — `playNote()`, `startPlayback()` and `loopPlayback()` must be called from a function that has a user-initiated event such as `key`, `touch`, `mouse` or `pointer` in its call stack. If these functions are called from non-user-initiated event, no error will be thrown but the audio will not play.

## Advanced Audio

To facilitate adding audio to inators, Music-inators includes [Tone.js](http://tonejs.github.io/), a javascript library by Yotam Mann. Tone.js is copyright © 2014-2019 Yotam Mann, and is distributed under the [MIT License](http://opensource.org/licenses/MIT).

Tone.js is a wrapper for WebAudio API which simplifies audio access with a consistent interface; developers wishing to go beyond the limited capabilities provided by Music-inators' `synth` and `player` objects can use the `synthObject()` and `playerObject()` functions to access the underlying Tone.js objects for further manipulation. For example, the code below creates a basic synth object and uses Tone.js to change the envelope of the sound:

    this.mySynth = this.addSynth();  // calling without a parameter produces a basic synth producing a sine wave tone
    this.synthObject(this.mySynth).set({
        envelope: {
            attack: 0.25,
            decay: 0.25,
            sustain: 0.5,
            release: 0.33
        }
    });

## MIDI Input

The `initializeMIDI()` function, when placed in the constructor, can be used to determine how incoming MIDI note events should be handled. Using this function will capture all "note on" and "note off" events by any connected MIDI device; other MIDI data will be ignored. The following code creates a synth that will be controlled by an MIDI devices connected to the user's system:

    constructor(whichCanvas) {
        ...
    
        this.mySynth = this.addSynth('piano');
        this.initializeMIDI(this.noteOn, this.noteOff);
    
        ...
    }
    
    noteOn(midiVal) {
        this.playNote(this.mySynth, this.midiToFreq(midiVal));
    }
    noteOff(midiVal) {
        this.stopNote(this.mySynth, this.midiToFreq(midiVal));
    }
    

MIDI functionality is only available in browsers which support WebMIDI; in browsers like Safari which do not support Web MIDI, `initializeMIDI()` returns `false` and otherwise has no effect.