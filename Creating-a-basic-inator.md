# Creating a basic inator

To simplify organization, the code for a specific interactive figure or "inator" should be placed in a separate JavaScript file. In the example below, we'll build a simple inator called "clickcounter," which will be stored in a file called `clickcounter.js` that is stored in the `js` folder.

## Setting up the site

If you haven't already, copy the `js` and `font` folders to your site's root folder and create a new HTML file named `index.html` containing the following code (this code is explained in detail in [Adding Music-inators to your page](https://github.com/tobyrush/music-inators/wiki/Adding-Music%E2%80%90inators-to-your-site).)

    <html>
      <head>
        <title>My Web Page</title>
        <script src="js/inator.js" defer></script>
        <script src="js/clickcounter.js" defer></script>
      </head>
      <body onload="initialize();">
        <h1>Tryout this click counter:</h1>
        <canvas id="clickcounter"></canvas>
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

## Drawing an interface

