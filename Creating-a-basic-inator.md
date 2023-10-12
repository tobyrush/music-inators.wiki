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
            super(whichCanvas, {
                // create event registry (mouse events, keyboard events, etc.)
            });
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

## Interaction

So far, so good, but the point of Music-inators is to make interactive figures, so we need to be able to respond to user events like keypresses and mouse clicks. For that, we need to add code to the inator's Constructor, specifically as parameters to the `super()` call.

Let's add some code to detect when the user clicks our blue rectangle. To do that, we need to create an event registry: a "to do" list for specific types of events. Add the following code immediately below the comment `// create event registry (...)`:

    pointerdown: (e) => {
        if (this.isEventPositionInRect(e, 10, 10, 80, 30)) {
            alert("You clicked it!");
        }
    }

