### Syntax

    frequency = this.midiToFreq(midiValue, [a4]);

### Parameters

`midiValue` (number) An integer representing pitch in MIDI format, where C4 = 60.

`a4` (number) The frequency of A4 in Hertz. This parameter is optional; if omitted, it defaults to `440`.

### Return value

`frequency` (number) A frequency value in Hertz which corresponds to the passed MIDI note value.

### Description

Converts the passed MIDI note value to the pitch's frequency in Hertz in a 12-TET system based a frequency of A4 passed in the a4 parameter. The following code will add an on-screen keyboard which plays notes when clicked:

    constructor(whichCanvas) {
        // ...other code, including call to super();
                                     
        this.synth = addSynth();
        myKeyboardIndex = this.addKeyboard(25, 25, 50, 50, 2, true,
            this.noteOn,
            this.noteOff
        );
    }
    
    noteOn(midiNote) {
        this.playNote(this.synth, this.midiToFreq(midiNote);
    }
    
    noteOff(midiNote) {
        this.stopNote(this.synth, this.midiToFreq(midiNote);
    }