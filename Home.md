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

## Methods & Properties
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
    * [addStaff()](https://github.com/tobyrush/music-inators/wiki/addStaff())
    * [addNote()](https://github.com/tobyrush/music-inators/wiki/addNote())
    * [addMIDINote()](https://github.com/tobyrush/music-inators/wiki/addMIDINote())
    * [addStaffNote()](https://github.com/tobyrush/music-inators/wiki/addStaffNote())
    * [addDots()](https://github.com/tobyrush/music-inators/wiki/addDots())
    * [addAccidental()](https://github.com/tobyrush/music-inators/wiki/addAccidental())
    * [addStem()](https://github.com/tobyrush/music-inators/wiki/addStem())
    * [addNotehead()](https://github.com/tobyrush/music-inators/wiki/addNotehead())
    * [getXFromStaffX()](https://github.com/tobyrush/music-inators/wiki/getXFromStaffX())
    * [getYFromStaffY()](https://github.com/tobyrush/music-inators/wiki/getYFromStaffY())
    * [getStaffXFromX()](https://github.com/tobyrush/music-inators/wiki/getStaffXFromX())
    * [getStaffYFromY()](https://github.com/tobyrush/music-inators/wiki/getStaffYFromY())
    * [setClef()](https://github.com/tobyrush/music-inators/wiki/setClef())
    * [setKey()](https://github.com/tobyrush/music-inators/wiki/setKey())
    * [setStaffColor()](https://github.com/tobyrush/music-inators/wiki/setStaffColor())
    * [showStaff()](https://github.com/tobyrush/music-inators/wiki/showStaff())
    * [hideStaff()](https://github.com/tobyrush/music-inators/wiki/hideStaff())
### Drawing
* Shapes
    * [drawLine()](https://github.com/tobyrush/music-inators/wiki/drawLine())
    * [drawRect()](https://github.com/tobyrush/music-inators/wiki/drawRect())
    * [fillRect()](https://github.com/tobyrush/music-inators/wiki/fillRect())
    * [drawSquare()](https://github.com/tobyrush/music-inators/wiki/drawSquare())
    * [fillSquare()](https://github.com/tobyrush/music-inators/wiki/fillSquare())
    * [drawRoundRect()](https://github.com/tobyrush/music-inators/wiki/drawRoundRect())
    * [fillRoundRect()](https://github.com/tobyrush/music-inators/wiki/fillRoundRect())
    * [drawRoundSquare()](https://github.com/tobyrush/music-inators/wiki/drawRoundSquare())
    * [fillRoundSquare()](https://github.com/tobyrush/music-inators/wiki/fillRoundSquare())
    * [drawCircle()](https://github.com/tobyrush/music-inators/wiki/drawCircle())
    * [fillCircle()](https://github.com/tobyrush/music-inators/wiki/fillCircle())
    * [drawShape()](https://github.com/tobyrush/music-inators/wiki/drawShape())
    * [fillShape()](https://github.com/tobyrush/music-inators/wiki/fillShape())
    * [drawBezierShape()](https://github.com/tobyrush/music-inators/wiki/drawBezierShape())
    * [fillBezierShape()](https://github.com/tobyrush/music-inators/wiki/fillBezierShape())
    * [drawArc()](https://github.com/tobyrush/music-inators/wiki/drawArc())
    * [fillArc()](https://github.com/tobyrush/music-inators/wiki/fillArc())
    * clear()
* Text & Braille Characters
    * [drawText()](https://github.com/tobyrush/music-inators/wiki/drawText())
    * [getTextWidth()](https://github.com/tobyrush/music-inators/wiki/getTextWidth())
    * [drawBraille()](https://github.com/tobyrush/music-inators/wiki/drawBraille())
* Waveform Diagrams
    * [plotFunction()](https://github.com/tobyrush/music-inators/wiki/plotFunction())
### Sound & Audio
* Sound
    * [addSoundButton()](https://github.com/tobyrush/music-inators/wiki/addSoundButton())
    * [sound()](https://github.com/tobyrush/music-inators/wiki/sound())
    * [setSound()](https://github.com/tobyrush/music-inators/wiki/setSound())
* Synths
    * [addSynth()](https://github.com/tobyrush/music-inators/wiki/addSynth())
    * [playNote()](https://github.com/tobyrush/music-inators/wiki/playNote())
    * [stopNote()](https://github.com/tobyrush/music-inators/wiki/stopNote())
    * [getSynthVolume()](https://github.com/tobyrush/music-inators/wiki/getSynthVolume())
    * [setSynthVolume()](https://github.com/tobyrush/music-inators/wiki/setSynthVolume())
* Audio Players
    * [addPlayer()](https://github.com/tobyrush/music-inators/wiki/addPlayer())
    * [startPlayback()](https://github.com/tobyrush/music-inators/wiki/startPlayback())
    * [loopPlayback()](https://github.com/tobyrush/music-inators/wiki/loopPlayback())
    * [stopPlayback()](https://github.com/tobyrush/music-inators/wiki/stopPlayback())
    * [getPlayerVolume()](https://github.com/tobyrush/music-inators/wiki/getPlayerVolume())
    * [setPlayerVolume()](https://github.com/tobyrush/music-inators/wiki/setPlayerVolume())
* MIDI
    * [intializeMIDI()](https://github.com/tobyrush/music-inators/wiki/intializeMIDI())
* Utilities
    * [midiToAccidental()](https://github.com/tobyrush/music-inators/wiki/midiToAccidental())
    * [midiToDiatonicPitchClass()](https://github.com/tobyrush/music-inators/wiki/midiToDiatonicPitchClass())
    * [midiToFreq()](https://github.com/tobyrush/music-inators/wiki/midiToFreq())
    * [midiToNoteName()](https://github.com/tobyrush/music-inators/wiki/midiToNoteName())
    * [midiToNoteOctave()](https://github.com/tobyrush/music-inators/wiki/midiToNoteOctave())
    * [midiToStaffNote()](https://github.com/tobyrush/music-inators/wiki/midiToStaffNote())
### Other
* Power
    * [addPowerButton()](https://github.com/tobyrush/music-inators/wiki/addPowerButton())
    * [power()](https://github.com/tobyrush/music-inators/wiki/power())
    * [setPower()](https://github.com/tobyrush/music-inators/wiki/setPower())
    * [autoPowerOn](https://github.com/tobyrush/music-inators/wiki/autoPowerOn)
* Geometry
    * [getEventPosition()](https://github.com/tobyrush/music-inators/wiki/getEventPosition())
    * [isEventPositionInRect()](https://github.com/tobyrush/music-inators/wiki/isEventPositionInRect())
    * [isEventPositionInCircle()](https://github.com/tobyrush/music-inators/wiki/isEventPositionInCircle())
    * [isEventPositionInTriangle()](https://github.com/tobyrush/music-inators/wiki/isEventPositionInTriangle())
    * [isEventPositionInQuadrilateral()](https://github.com/tobyrush/music-inators/wiki/isEventPositionInQuadrilateral())
    * [x()](https://github.com/tobyrush/music-inators/wiki/x())
    * [y()](https://github.com/tobyrush/music-inators/wiki/y())
    * [unx()](https://github.com/tobyrush/music-inators/wiki/unx())
    * [uny()](https://github.com/tobyrush/music-inators/wiki/uny())
    * [scaleXToY()](https://github.com/tobyrush/music-inators/wiki/scaleXToY())
    * [scaleYToX()](https://github.com/tobyrush/music-inators/wiki/scaleYToX())
    * [width()](https://github.com/tobyrush/music-inators/wiki/width())
    * [height()](https://github.com/tobyrush/music-inators/wiki/height())
    * [distance()](https://github.com/tobyrush/music-inators/wiki/distance())
* Utilities
    * [myCanvas](https://github.com/tobyrush/music-inators/wiki/myCanvas)
    * [myDocument](https://github.com/tobyrush/music-inators/wiki/myDocument)
    * [myWindow](https://github.com/tobyrush/music-inators/wiki/myWindow)
    * [darkMode](https://github.com/tobyrush/music-inators/wiki/darkMode)
    * [getParam()](https://github.com/tobyrush/music-inators/wiki/getParam())
    * [setAriaStatus()](https://github.com/tobyrush/music-inators/wiki/setAriaStatus())
    * [setAriaLabel()](https://github.com/tobyrush/music-inators/wiki/setAriaLabel())
    * [enableMouseWheel()](https://github.com/tobyrush/music-inators/wiki/enableMouseWheel())
