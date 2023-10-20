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
        //