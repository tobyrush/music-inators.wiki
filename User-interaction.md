# User interaction

Music-inators can respond to user interaction in two ways: through the use of prebuilt controls, and through event handling.

Prebuilt controls such as buttons, keyboards and sliders have user interaction built in; functions are passed as parameters to respond to specific events like sliders being adjusted and keys being pressed.

For all other interactions, events such as mouse clicks and keypresses are managed with event handlers.

## Event handling

User Events are handled by adding handlers to the Inator's event registry. The event registry is defined in the local variable `eventRegistry` in the constructor, and should take the following form:

    { eventName1: handlerFunction1, eventName2: handlerFunction2, ... eventNameN, handlerFunctionN }

Handler functions are passed a single parameter: a javascript `event` object containing information about the event.