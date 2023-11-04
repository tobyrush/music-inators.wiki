### Syntax

    this.setAriaStatus(statusString, [brailleText]);

### Parameters

`statusString` (string) A descriptive message to be presented to the user.

`brailleText` (string) A string to be included as an ARIA braille label. This parameter is optional; if omitted, no text is displayed.

### Return value

This function does not return a value.

### Description

`setAriaStatus()` presents the user a WAI-ARIA-compliant status message. These messages are present in HTML but not normally shown in the standard graphic user interface. They are, however, used by utilities such as screenreaders, which depends upon them to provide a secondary user interface for users do not use the graphic interface.

If the optional `brailleText` parameter is included, the passed string, which should be written in ASCII braille, will be included as an `aria-braillelabel` parameter, which is generally presented to the user on an attached refreshable braille display.

Developers should use `setAriaStatus()` to provide feedback to user interaction, especially key presses. Status messages should be brief and descriptive and should spell out common musical symbols such as "sharp" and "flat."