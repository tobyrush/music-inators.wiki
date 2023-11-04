### Syntax

    this.darkMode

### Value

(object) A value indicating whether or not the user's browser is currently set to dark mode.

### Description

`darkMode` returns `true` if dark mode is currently enabled and `false` if it is not. The variable is automatically updated when the user switches to and from dark mode.

The following code, if added to the inator's constructor function, will call `modeSwitch()` when the user switches to or from dark mode.

    this.myWindow.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', this.modeSwitch.bind(this));