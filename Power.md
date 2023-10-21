# Power

Web pages can contain multiple Music-inators, each of which can feature audio, animation, and other elements that capture user attention and require processor resources.

To promote good web citizenship, Music-inators include a built-in structure, Inator Power, which can be used to govern inators efficiently.

Inator Power acts as an internal flag which can be set or read. To read the current Inator Power setting, use `this.power()`:

    var powerIsOn = this.power();  // returns true if power is on, false if power is off

To set the current Inator Power setting, use `this.setPower()`:

    var powerIsOn = this.power();  // returns false
    this.setPower(true);
    powerIsOn = this.power();      // returns true

Setting Inator Power has no direct effect other than changing this flag, but it can be used to check whether or not attention- or processor-intensive activities should run:

    if (this.power()) {
        // play music, start animation, etc.
    }

In addition to being set manually, however, Inator Power can be controlled automatically:

* When the inator is scrolled out of the viewport, Inator Power is automatically turned off.
* If `this.autoPowerOn` is set to `true`, Inator Power is automatically turned on when the inator is scrolled into the viewport.

Using `this.autoPowerOn` will not allow the use of functions like `Tone.start()` which must be originated from a deliberate user action.

## Power Buttons

Music-inators provides a Power Button control, which will indicate the current Inator Power setting and allow the user to turn it on or off.

    this.addPowerButton(10,10);   // adds a power button near the upper left corner of the inator

Because it is a custom control, `this.addPowerButton()` must be called in the inator's constructor.
