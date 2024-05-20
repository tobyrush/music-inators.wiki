Music-inators provides some predefined variables for convenience and to promote consistency.

## Colors

The following values can be used in place of hexadecimal color codes (like `'#ff0000'`):

    this.lightRed        this.red           this.darkRed
    this.lightOrange     this.orange        this.darkOrange
    this.lightYellow     this.yellow        this.darkYellow
    this.lightGreen      this.green         this.darkGreen
    this.lightBlue       this.blue          this.darkBlue
    this.lightPurple     this.purple        this.darkPurple
    this.lightPink       this.pink          this.darkPink
    this.black           this.darkGray      this.gray
    this.lightGray       this.darkWhite     this.white

The following colors have 50% opacity:

    this.transparentRed
    this.transparentOrange
    this.transparentYellow
    this.transparentGreen
    this.transparentBlue
    this.transparentPurple
    this.transparentPink
    this.transparentBlack
    this.transparentWhite

The following colors have 93% opacity:

    this.frostedRed
    this.frostedOrange
    this.frostedYellow
    this.frostedGreen
    this.frostedBlue
    this.frostedPurple
    this.frostedPink
    this.frostedBlack
    this.frostedWhite

## Dark mode

All the colors listed above are responsive to the user's dark mode setting; when dark mode is engaged:

* Neutral colors (`black`, `darkGray`, `gray`, `lightGray`, `darkWhite` and `white`) are inverted so, for example, `black` appears as `white`
* `dark` hues and `light` hues are reversed
* Some colors are altered slightly to provide better contrast in dark environments

It is recommended that staff notation not be presented as light figures against a dark background. To facilitate this, the following values should be used for when using staff notation:

    this.notationFigureColor
    this.notationBackgroundColor

When the user engages dark mode, these colors are not inverted, but are replaced with colors that show dark-on-light with lower contrast. Staff drawing functions like `addStaff()` and `addNote()` use `this.notationFigureColor` by default.

## Other values

Music-inators includes the Bravura font for drawing music notation symbols. The following values are provided to facilitate the use common music notation symbols:

    this.flatSymbol           // returns '\ue260'
    this.naturalSymbol        // returns '\ue261'
    this.sharpSymbol          // returns '\ue262'
    this.doubleSharpSymbol    // returns '\ue263'
    this.doubleFlatSymbol     // returns '\ue264'
    this.tripleSharpSymbol    // returns '\ue265'
    this.tripleFlatSymbol     // returns '\ue266'

