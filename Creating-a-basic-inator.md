# Creating a basic inator

To simplify organization, the code for a specific interactive figure or "inator" should be placed in a separate JavaScript file. In the example below, we'll build a simple inator called "clickcounter," which will be stored in a file called `clickcounter.js` that is stored in the `js` folder.

## Setting up the site

If you haven't already, copy the `js` and `font` folders to your site's root folder and create a new HTML file named `index.html` containing the following code (this code is explained in detail in [Adding Music-inators to your page](https://github.com/tobyrush/music-inators/wiki/Adding-Music%E2%80%90inators-to-your-site).)

    <html>
      <head>
        <title>Click Counter</title>
        <script src="js/inator.js" defer></script>
        <script src="js/clickcounter.js" defer></script>
      </head>
      <body onload="initialize();">
        <h1>Try out this click counter:</h1>
        <canvas style="width: 500px; height: 250px" id="clickcounter"></canvas>
      </body>
    </html>

## Template files

Music-inators comes with two template files to simplify the creation of new inators. `_template-annotated.js` is a template that contains many of the most commonly used functions and structures as comments, and `_template-brief.js` is a stripped-down file that contains only the necessary code framework to make the inator work.

For this example, make a copy of `_template-brief.js` in the `js` folder and rename it to `clickcounter.js`.

Open this file, which should contain the following code:

    class InatorName extends Inator {
        constructor(whichCanvas) {
            var eventRegistry = {
                // create event registry (mouse events, keyboard events, etc.)
            };
            super(whichCanvas, eventRegistry);
            // initialize variables & built-in widgets (keyboards, sliders, etc.)
            this.draw();
        }
        
        draw() {
            this.clear();
            super.draw();
            // draw interface
        }
    }
    
    window.inators.push(new InatorName(document.querySelector('#classname')));

First, replace the `classname` placeholder in the last line with the `id` from our `<canvas>` object:

`window.inators.push(new InatorName(document.querySelector('#clickcounter')));`

Then, replace the `InatorName` placeholder in the first and last lines with our unique name. (It's a good practice to capitalize class names in JavaScript, so we'll do that here.)

`class ClickCounter extends Inator {`

`window.inators.push(new ClickCounter(document.querySelector('#clickcounter')));`

At this point, if you open your page in a web browser, it should load with no errors, but the inator will be blank, since we haven't added any code to create an interface. Let's do that next!

## Drawing the interface

The `draw()` function is responsible for creating the visual interface of your inator. While `draw()` is called when the page loads, it is also called whenever you need to refresh the interface. The template includes two lines of code at the beginning of this function:

* `this.clear();` erases the canvas so it's ready for you to draw. It may seem inefficient to erase the whole canvas and start over every time you need to make a change, it is actually common practice and modern web browsers do it so quickly that the drawing is imperceptible.
* `super.draw();` this line instructs the inator to update any controls, such as sliders, staves and keyboards.

After these two lines, you can include code to draw your interface. Let's draw a solid blue rectangle that will become a button. Add this code below the comment `// draw interface`:

`this.fillRect(10, 10, 80, 30, this.blue);`

Let's look at the different parts of this line:

* `this.fillRect()`: `fillRect()` is an inator method that draws a filled rectangle. Note that `this` always represents the current inator, so we have to call methods in the `this.methodName()` format for it to work.
* `10, 10, 80, 30`: these parameters represent the location and size of the rectangle. The first two numbers are the location of the top left corner of the rectangle, and the second two represent the width and height of the rectangle, respectively. All inator coordinates and measurements are expressed as percentage of height and width of the inator, so it's important to think about the size of your inator. In this case, we've set the inator to be 500 pixels wide and 250 pixels tall, so horizontal units will be twice as large as vertical units.
* `this.blue`: Music-inators provides a set of standard colors you can use; these colors are designed to provide good contrast and automatically adapt based on the dark mode setting of the user's web browser. If you prefer, you can use standard JavaScript hexadecimal color codes in the `'#RRGGBB'` format.

Let's add another line of code after that one:

`this.drawRect(0.5, 0.5, 99, 99, this.black, 0.25);`

`drawRect()`, as you might guess, works similarly to `fillRect()` — but instead of filling the rectangle with color, it just draws the border of the rectangle. It requires one more parameter after the line color: `0.25` indicates the width of the line used to draw. (For values that aren't necessarily vertical or horizontal, Music-inators calculates them based on the inator's width.)

Lastly, let's add some text:

`this.drawText(50, 50, "Hello!", 25, "center", "normal", this.red);`

As you might guess, this line draws some text on the screen. The parameters include: the location of the text (`50,50`), the text to draw (`"Hello!"`), the height of the text (`25`), how the text is justified (`"center"`), the style of the text (`"normal"`), and the color of the text (`"this.red"`).

At this point, if you save your file and open it in a browser, you'll see your inator's interface: a blue rectangle and some red text inside a black rectangle.

That is, unless you have your computer and/or browser set to dark mode, in which case you're likely wondering what's going on! As a means of promoting accessibility, Music-inators supports dark mode settings by default, so `this.white` appears dark and `this.black` appears white. It looks funky right now because the rest of our page isn't responsive to dark mode, so flip back over to HTML file and add this line to your `<head>` section:

`<style>@media screen and (prefers-color-scheme: dark) { body { background-color: #333; color: #fff; } }</style>`

Now if you're in dark mode and you refresh the page you'll see the inator matches the rest of the page, and updates automatically when you switch dark mode off.

## Interaction

So far, so good, but the point of Music-inators is to make interactive figures, so we need to be able to respond to user events like keypresses and mouse clicks. For that, we need to add code to the inator's Constructor, specifically as parameters to the `super()` call.

Let's add some code to detect when the user clicks our blue rectangle. To do that, we need to create an event registry: a "to do" list for specific types of events. Add the following code immediately below the comment `// create event registry (...)`:

    pointerdown: (e) => {
        if (this.isEventPositionInRect(e, 10, 10, 80, 30)) {
            alert("You clicked it!");
        }
    }

The `e` is the JavaScript `event` that gets passed to your code, which contains information about the event. In our case, we're responding to the `pointerdown` event, which happens when the user clicks on the inator. (In fact, `mousedown` catches this as well, but `pointer down` also covers when the user is on a tablet and _touches_ the inator, which `mousedown` doesn't catch.)

Our code uses `this.isEventPositionInRect()`, which is a handy way to take an event (`e`) and determine if its location was inside a specific rectangle. To test this out, we call `alert()`, which causes a dialog box to pop up with some text. Try it — if you open the page in the browser, you can click on the blue rectangle and you should see our message. Note that if you click in the inator outside the box, the box should not appear.

## Other initialization

Our click counter isn't really counting anything, so let's fix that. Let's make a variable that keeps track of clicks. We'll put this in the constructor as well, after the call to `super()` but before the call to `this.draw()` that draws the interface for the first time. Add the following line immediately under the comment `// initialize variables & built-in widgets`:

`this.numberOfClicks = 0;`

This creates a variable, `numberOfClicks` that is attached to the inator and sets it to zero. Next, let's change our line in `this.draw()` to show this variable instead of our friendly greeting:

`this.drawText(50, 50, this.numberOfClicks, 25, "center", "normal", this.red);`

Lastly, delete the `alert()` call in our `pointerdown` event handler and replace it with the following line, which increments our variable:

`this.numberOfClicks++;`

If you try it out in the browser now, you'll see our "Hello!" replaced with "0", and if you click the box... nothing happens!

Why? In fact, clicking does call our `pointerdown` handler, and the variable does get incremented... but the interface doesn't change because we haven't refreshed it! After the `this.numberOfClicks++;` line, add one more line:

`this.draw();`

This tells the web browser to refresh the interface after incrementing the variable. Run it now and see how high you can get that number! I'll wait...

## Controls

Inators provide a few specialized more complicated interface elements that you might find useful: a few different slider controls, a piano keyboard control, automatic staff notation, and a few buttons.

To add these specialized elements, you need to add them in the Inator's constructor, rather than the `draw()` method. Let's add a keyboard control; add the following line under the line `this.numberOfClicks++;`:

`this.addKeyboard(5, 60, 30, 20, 60, true, this.keyDown);`

In this line:

* `5,60,30,20` are the location and size of the keyboard; just like `fillRect()`, it's x, y, width and height.
* `60` is the pitch on the left end of the keyboard, given as a MIDI pitch value. (60 is middle C.)
* `true` indicates that the keyboard should be enabled; if we passed `false` here, the keyboard would appear greyed out until `this.enableKeyboard()` was called.
* `this.keyDown` is the function that will be called when a key on the keyboard is pressed. The function will be passed one value: the MIDI pitch value of the note that was pressed.

So now we need to create the `keydown()` function that this line calls. Right now, our Inator has only two functions: `constructor()` and `draw()`, but it's easy to add another one. Add the following right above the `draw()` function:

    keyDown(m) {
        this.numberOfClicks=m;
        this.draw();
    }

Now, if you save this and open the page in a browser, you'll see a keyboard has been added to our figure, and if you click on one of the keys, the number changes to show the MIDI value of the key you pressed. (Not the most useful application of these tools, I know, but you get the idea.)

Let's add another more complex element: a staff. Under our `addKeyboard()` line in the constructor, add the following:

`this.myStaff = this.addStaff(70,60,30,20,'treble');`

`addStaff()` takes the usual first four parameters — x, y, width and height — and the fifth parameter is probably pretty obvious: the type of clef to use for the staff. But you might notice we're using this function a little differently; we're taking its return value and storing it in the variable `this.myStaff`. What's being stored is an index number that refers to this staff; you'll see how it becomes useful later.

If you open the page now, you'll see our staff on the right side of our figure. If you're in dark mode, you might notice that the staff is drawn in black, not white... that's because white-on-black music notation is hard for most people to deal with. For inators that center on music notation, you might consider taking advantage of the fact that `this.clear()` takes an optional color parameter:

`this.clear(this.notationBackgroundColor);`

This will clear the canvas with `this.notationBackgroundColor`, a pale white color that provides a low contrast background for staves (which are drawn using `this.notationFigureColor`).

Anyway, let's hook our staff up to the keyboard. After our call to `addStaff()`, add the following line to set up another variable:

`this.currentNote = null;`

Go to our `keyDown()` function and change it to:

    keyDown(m) {
        this.currentNote = m;
        this.draw();
    }

Finally, add another line to the end of our `draw()` function:

`this.addMIDINote(this.myStaff,5,this.currentNote,true,'quarter');`

This is one of a few different ways to add a note to our staff. Let's look at the parameters:

* `this.myStaff`: Here's where we use that index value: this parameter indicates which staff to add the note to, in case you have multiple staves in your inator.
* `5`: This is the horizontal coordinate; it specifies how far from the left edge of the staff the note should appear. This value is measured in staff spaces, or the distance between two staff lines. For these horizontal measurements, think of these units as squares that fit between staff lines.
* `this.currentNote`: this specifies the pitch of the note; `this.addMIDINote()` takes a MIDI pitch value, which in our case we've stored in the `this.currentNote` variable.
* `true`: this parameter specifies whether or not to use sharps to notate chromatic notes; since this is set to `true`, the half step between C and D will be notated as C sharp; if this were set to `false`, it would be notated as D flat.
* `'quarter'`: this specifies the type of note to notate; `'quarter'` obviously specifies a quarter note. There are quite a few possible values possible here, for example `'sixtyFourth'`, `'doubleWhole`, and `triangle`.

If you refresh the web page now, the staff will still be blank (because if you pass `null` as a MIDI note value, it doesn't notate anything). But if you click on the piano keyboard, you should see the clef come to life with the note being played!

## Audio

Let's do one more pretty important thing for our example: make the piano keyboard actually play sounds. Rather than re-invent the wheel, Music-inators makes use of the excellent WebAudio wrapper library Tone.js. Of course, developers who are familiar with the WebAudio API can use those functions directly, but Tone.js provides a lot of helpful tools that make things easier.

To get things started, let's create a synthesizer that our keyboard can control. Add this line to the constructor before our call to `this.draw()`:

`this.synth = new Tone.Synth().toDestination();`

In this line, `new Tone.Synth()` creates a new synthesizer object, and `toDestination()` connects the synthesizers outputs to the system audio destination (i.e., the user's computer speakers or headphones). This newly created object is assigned to the variable `this.synth`.

Before any audio can be played, the audio system has to be initialized by calling `Tone.start()`. This initialization, however, has to be called as a result of an active user action, like a mouse click or a keypress. If you call `Tone.start()` from `<body onload=''>`, for example, it will result in an error and audio won't play. This is so that users aren't blasted with music by surprise!

Fortunately, you can call `Tone.start()` multiple times, and calls after the first are simply ignored. So in our case it makes sense to call it when the user clicks on the keyboard. Let's add a few lines to our `keyDown()` function:

    keyDown(m) {
        this.currentNote = m;
        Tone.start();
        this.synth.triggerAttack(this.midiToFreq(this.currentNote));
        this.draw();
    }

In addition to `Tone.start()`, we tell `this.synth` to start playing a note, and we use the built in `this.midiToFreq()` function to convert our MIDI pitch value into a frequency value suitable for sending to the synthesizer.

You can try this now if you want, but if you think about it, we're going to have a problem: we're telling the synthesizer to start playing notes, but we're not saying anything about stopping the notes yet! For that, we need to go back to our `addKeyboard()` function and add another parameter:

`this.addKeyboard(5,60,30,20,60,true,this.keyDown,this.keyUp);`

This last parameter specifies an option function to call when a key is released. Below our `keyDown()` function, let's add a `keyUp()` function:

    keyUp() {
        this.synth.triggerRelease();
    }

While `keyUp()` does get passed the MIDI pitch value as well, we're going to ignore it here; for our example, we're only worrying about playing one note at a time, so `triggerRelease()` will just stop whichever note is playing.

Try it out now... it's no Steinway, but your little computer keyboard should now be wired for sound!

To sum things up, here are the complete files. First, your HTML file:

    <html>
        <head>
            <title>Click Counter</title>
            <script src="js/inator.js" defer></script>
            <script src="js/clickcounter.js" defer></script>
            <style>@media screen and (prefers-color-scheme: dark) { body { background-color: #333; color: #fff; } }</style>
        </head>
        <body onload="initialize();">
            <h1>Try out this click counter:</h1>
            <canvas style="width: 500px; height: 250px" id="clickcounter"></canvas>
        </body>
    </html>

And then your Javascript file, `clickcounter.js`:

    class ClickCounter extends Inator {
        constructor(whichCanvas) {
            var eventRegistry = {
                // create event registry (mouse events, keyboard events, etc.)
                pointerdown: (e) => {
                    if (this.isEventPositionInRect(e, 10, 10, 80, 30)) {
                        this.numberOfClicks++;
                        this.draw();
                    }
                }
            };
            super(whichCanvas, eventRegistry);
            // initialize variables & built-in widgets (keyboards, sliders, etc.)
            this.numberOfClicks = 0;
            this.addKeyboard(5,60,30,20,60,true,this.keyDown,this.keyUp);
            this.myStaff = this.addStaff(65,60,25,20,'treble');
            this.currentNote = null;
            this.synth = new Tone.Synth().toDestination();
            this.draw();
        }
    
        keyDown(m) {
            this.currentNote=m;
            Tone.start();
            this.synth.triggerAttack(this.midiToFreq(this.currentNote));
            this.draw();
        }
    
        keyUp() {
            this.synth.triggerRelease();
        }
    
        draw() {
            this.clear();
            super.draw();
            // draw interface
            this.fillRect(10, 10, 80, 30, this.blue);
            this.drawRect(0.5, 0.5, 99, 99, this.black, 0.25);
            this.drawText(50, 50, this.numberOfClicks, 25, "center", "normal", this.red);
            this.addMIDINote(this.myStaff,7,this.currentNote,true,'quarter');
        }
    }
    
    window.inators.push(new ClickCounter(document.querySelector('#clickcounter')));