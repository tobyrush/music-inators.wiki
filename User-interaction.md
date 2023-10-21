# User interaction

Music-inators can respond to user interaction in two ways: through the use of prebuilt controls, and through event handling.

Prebuilt controls such as buttons, keyboards and sliders have user interaction built in; functions are passed as parameters to respond to specific events like sliders being adjusted and keys being pressed.

For all other interactions, events such as mouse clicks and keypresses are managed with event handlers.

## Event handling

User Events are handled by adding handlers to the Inator's event registry. The event registry is defined in the local variable `eventRegistry` in the constructor, and should take the following form:

    { eventName1: handlerFunction1, eventName2: handlerFunction2, ... eventNameN, handlerFunctionN }

Handler functions are passed a single parameter: a javascript `event` object containing information about the event. For example, the following event registry sets a variable when the user presses any key on the keyboard while the inator has focus:

    { keydown: (e) => { this.keyWasPressed = true } }

To determine which key was pressed, use the passed `event` object:

    { keydown: (e) => { if (e.code == 'ArrowUp') { this.upArrowWasPressed = true } }

While there are separate `mouse` and `touch` events, it is recommended to use `pointerdown`, `pointerup` and `pointermove`, which capture both kinds of inputs. Location of pointer events can be determined in two ways:

* Using `this.getEventPosition()`, which returns an object with two properties, `x` and `y`, showing the location of the pointer event. These coordinates are local to the inator — so `0,0` references the top left corner of the inator canvas — and are expressed as a percentage of inator width and height, respectively.
* Using `this.isEventPositionInRect()`, `this.isEventPositionInCircle()`, `this.isEventPositionInTriangle()` or `this.isEventPositionInQuadrilateral()`, which return a boolean value indicating whether or not the pointer event occurred within the boundaries of the shape described by the function's parameters.

It is recommended that inators use only `pointer` events and `key` events to keep inators intuitive and accessible.

## Scrolling

Inators can use `this.enableMouseWheel()` to react to the user scrolling the mouse wheel, which is usually replicated on trackpads as scrolling with two fingers. It is recommended that this not be used for individual controls, but as an action that applies to the entire inator (for example, treating the inator as a viewport on a larger canvas).