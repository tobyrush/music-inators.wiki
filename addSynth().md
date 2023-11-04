### Syntax

    synthNum = this.addSynth([instrument]);

### Parameters

`instrument` (string, optional) The name of an optional instrument sound to use. Available options are `'bass-electric'`, `'bassoon'`, `'cello'`, `'clarinet'`, `'contrabass'`, `'flute'`, `'french-horn'`, `'guitar-acoustic'`, `'guitar-electric'`, `'guitar-nylon'`, `'harmonium'`, `'harp'`, `'organ'`, `'piano'`, `'saxophone'`, `'trombone'`, `'trumpet'`, `'tuba'`, `'violin'`, `'xylophone'` or an empty string (`''`). This parameter is optional; if omitted, this parameter defaults to an empty string (`''`), which will result in a basic sine-wave synthesized tone.

### Return value

`synthNum` (number) An index which refers to the newly synth object, which can be passed to `playNote()` and `stopNote()` to play the synthesizer.

### Description

This function creates a single synthesizer object which can be controlled by calling `playNote()` and `stopNote()`. When the `instrument` parameter is set to the name of an instrument like `'piano'` or `'flute'`, this function creates a sound source based on `Tone.Sampler()`  using a built-in set of audio samples. If this function is called without a parameter, it creates a sound source based on `Tone.Synth()`.
