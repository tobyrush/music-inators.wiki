Because they are specifically designed to facilitate adding musical elements to web pages, Music-inators include functions to simplify adding and controlling audio elements. Two standard elements are supported: **players**, which can play an associated audio file, and **synths**, which act as instruments which can be played by turning individual notes on and off.

## Players

The `addPlayer()` function can be used to create a player, a virtual object which can play a single audio file referenced by a URL passed as the function's parameter. For example, the following statement will create a player for an audio file named 

## Audio Initialization

As a way of protecting the user's experience, modern web browsers do not allow audio playback without a direct user interaction, such as a mouse click or a keyboard press. Because of this, audio functions which create sound — `playNote()`, `startPlayback()` and `loopPlayback()` must be called from a function that has a user-initiated event such as `key`, `touch`, `mouse` or `pointer` in its call stack. If these functions are called from non-user-initiated event, no error will be thrown but the audio will not play.




To facilitate adding audio to inators, Music-inators includes [Tone.js](http://tonejs.github.io/), a javascript library by Yotam Mann. Tone.js is copyright © 2014-2019 Yotam Mann, and is distributed under the [MIT License](http://opensource.org/licenses/MIT).

Tone.js is a wrapper for WebAudio API which simplifies audio access with a consistent interface; 