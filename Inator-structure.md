# Inator structure

Inators exist as Javascript subclasses of the `Inator` class. It is recommended to define each Inator in a separate file using the following structure, which is included this package as `_template-brief.js`:

    class InatorName extends Inator {
        constructor(whichCanvas) {
            var eventRegistry = { };
            super(whichCanvas, eventRegistry);
            this.draw();
        }
    
        draw() {
            super.draw();
        }
    }
    
    window.inators.push(new InatorName(document.querySelector('#classname')));

This file should be referenced in an HTML document which contains a `<canvas>` element with the `id` of `classname`.

Using this structure, `eventRegistry` should be an object containing name/value pairs of event handlers for the inator. Further initialization code can be added to the constructor function, and further drawing should be added to the `draw()` function. Other functions may be added to the class as necessary.

A heavily annotated template is available in the file `_template-annotated.js`.
