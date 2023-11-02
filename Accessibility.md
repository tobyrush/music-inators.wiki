The graphic nature of Music-inators can present challenges to people who are unable to use a mouse or touchscreen, and to people who rely on screen reading software to accommodate visual impairments. Inators can be made accessible for these users by ensuring that all controls have keyboard shortcuts, and by providing feedback using `setAriaStatus()` and `setAriaLabel()`.

## Keyboard shortcuts

All buttons and other controls in the graphic interface that are normally controlled using the mouse can and should have keyboard shortcuts. Handlers for keypresses should be included in the event registry in the inator's constructor:

    var eventRegistry = {
        keydown: (e) => {
            switch (e.code) {
                case "ArrowLeft":
                    this.moveLeft();
                    break;
                case "ArrowRight":
                    this.moveRight();
                    break;
            }
        }
    };

In addition to adding keyboard shortcuts, it is necessary to provide instructions for their use in an accessible way. This can be done by calling the `setAriaLabel()` function in the inator's constructor and providing concise yet comprehensive instructions with appropriate keyboard shortcuts.

## Accessible feedback

Screenreader-compatible feedback for user actions should be provided in event handlers by using the `setAriaStatus()` function. While feedback can be provided for mouse and touch events, it must be provided for keyboard events. This feedback should be a short phrase that describes the result of the user action. For example, if the `moveLeft()` function called in the code above moves a cursor within a 12 x 12 tone row matrix, accessible feedback should be included to describe the action and resulting status:

    moveLeft() {
        this.x = Math.max(0, this.x-1);
        this.setAriaStatus('Cursor moved one column left to ' + this.x + ', ' + this.y);
    }