# Music-inators

Music-inators is a JavaScript library that facilitates adding music-oriented interactive examples to any web page. In addition to general tools for interface design and interactivity, it provides tools specific to music, including staff notation, interactive keyboard diagrams, and methods to facilitate the use of WebAudio and WebMIDI.

## Getting Started
* [Adding Music-inators to your page](https://github.com/tobyrush/music-inators/wiki/Adding-Music%E2%80%90inators-to-your-page)
* [Creating a basic inator](https://github.com/tobyrush/music-inators/wiki/Creating-a-basic-inator)

## Fundamentals
* [Inator structure](https://github.com/tobyrush/music-inators/wiki/Inator-structure)
* [Coordinate systems](https://github.com/tobyrush/music-inators/wiki/Coordinate-systems)
* [Presets](https://github.com/tobyrush/music-inators/wiki/Presets)
* [Power](https://github.com/tobyrush/music-inators/wiki/Power)
* [User Interaction](https://github.com/tobyrush/music-inators/wiki/User-interaction)
* [Audio](https://github.com/tobyrush/music-inators/wiki/Audio)
* [Accessibility](https://github.com/tobyrush/music-inators/wiki/Accessibility)

## Methods
### Controls
* Sliders
    * [addSlider()](https://github.com/tobyrush/music-inators/wiki/addSlider())
    * [setSlider()](https://github.com/tobyrush/music-inators/wiki/setSlider())
    * [disableSlider()](https://github.com/tobyrush/music-inators/wiki/disableSlider())
    * [enableSlider()](https://github.com/tobyrush/music-inators/wiki/enableSlider())
    * [addSmallSlider()](https://github.com/tobyrush/music-inators/wiki/addSmallSlider())
    * [setSmallSlider()](https://github.com/tobyrush/music-inators/wiki/setSmallSlider())
    * [disableSmallSlider()](https://github.com/tobyrush/music-inators/wiki/disableSmallSlider())
    * [enableSmallSlider()](https://github.com/tobyrush/music-inators/wiki/enableSmallSlider())
* Keyboards
    * [addKeyboard()](https://github.com/tobyrush/music-inators/wiki/addKeyboard())
    * [disableKeyboard()](https://github.com/tobyrush/music-inators/wiki/disableKeyboard())
    * [enableKeyboard()](https://github.com/tobyrush/music-inators/wiki/enableKeyboard())
    * [pressKeyboardKey()](https://github.com/tobyrush/music-inators/wiki/pressKeyboardKey())
    * [releaseKeyboardKey()](https://github.com/tobyrush/music-inators/wiki/releaseKeyboardKey())
    * [fillKeyboardKey()](https://github.com/tobyrush/music-inators/wiki/fillKeyboardKey())
    * [clearKeyboardKey()](https://github.com/tobyrush/music-inators/wiki/clearKeyboardKey())
    * [markKeyboardKey()](https://github.com/tobyrush/music-inators/wiki/markKeyboardKey())
    * [unmarkKeyboardKey()](https://github.com/tobyrush/music-inators/wiki/unmarkKeyboardKey())
* Staves
    * addStaff()
    * addNote()
    * addMIDINote()
    * addStaffNote()
    * addDots()
    * addAccidental()
    * addStem()
    * addNotehead()
    * getXFromStaffX()
    * getYFromStaffY()
    * getStaffXFromX()
    * getStaffYFromY()
    * setClef()
    * setKey()
    * setStaffColor()
    * showStaff()
    * hideStaff()
### Drawing
* Shapes
    * drawLine()
    * drawRect()
    * fillRect()
    * drawSquare()
    * fillSquare()
    * drawRoundRect()
    * fillRoundRect()
    * drawRoundSquare()
    * fillRoundSquare()
    * drawCircle()
    * fillCircle()
    * drawShape()
    * fillShape()
    * drawBezierShape()
    * fillBezierShape()
    * drawArc()
    * fillArc()
    * clear()
* Text & Braille Characters
    * drawText()
    * getTextWidth()
    * drawBraille()
* Waveform Diagrams
    * plotFunction()
### Sound & Audio
* Sound
    * [addSoundButton()](https://github.com/tobyrush/music-inators/wiki/addSoundButton())
    * [sound()](https://github.com/tobyrush/music-inators/wiki/sound())
    * [setSound()](https://github.com/tobyrush/music-inators/wiki/setSound())
* Synths
    * addSynth()
    * playNote()
    * stopNote()
    * getSynthVolume()
    * setSynthVolume()
* Audio Players
    * addPlayer()
    * startPlayback()
    * loopPlayback()
    * stopPlayback()
    * getPlayerVolume()
    * setPlayerVolume()
* MIDI
    * intializeMIDI()
* Utilities
    * midiToAccidental()
    * midiToDiatonicPitchClass()
    * midiToFreq()
    * midiToNoteName()
    * midiToNoteOctave()
    * midiToStaffNote()
### Other
* Power
    * [addPowerButton()](https://github.com/tobyrush/music-inators/wiki/addPowerButton())
    * power()
    * setPower()
    * autoPowerOn
* Geometry
    * getEventPosition()
    * isEventPositionInRect()
    * isEventPositionInCircle()
    * isEventPositionInTriangle()
    * isEventPositionInQuadrilateral()
    * x()
    * y()
    * unX()
    * unY()
    * scaleXToY()
    * scaleYToX()
    * width()
    * height()
    * distance()
* Utilities
    * myCanvas
    * myDocument
    * myWindow
    * darkMode
    * getParam()
    * setAriaStatus()
    * setAriaLabel()
    * enableMouseWheel()