# Adding Music-inators to your site

To add Music-inators to your site, copy the `js` and `font` folders to your site's main directory. Then, to include an inator — an individual interactive figure — on your page, add the following code to the page's HTML:

## Connect to the main library

In the `<head>` section, add the following line:

    `<script src="js/inator.js" defer></script>`

If you placed the `inator.js` file in a different location, adjust the pathname in the `src` parameter accordingly. This connects your page to the main Music-inators library file, and only needs to be done once per page.

## Add initialization code

Change your opening `<body>` tag to add an `onload` parameter:

    `<body onload="initialize();">`

This initializes all the inators on the page — creating controls and drawing interfaces — when the page loads.

## Add a specific inator

Inators exist on your page as `<canvas>` objects, and each one should be given an individual name. The examples below refer to a hypothetical inator called "noisemaker".

First, add a `<canvas>` element to the `<body>` of your page in the location where you want the inator to appear, with the `id` parameter set to the name of the inator:

    `<canvas id="noisemaker"></canvas>`

You may specify a size for the canvas using CSS or with a `style` parameter.

Next, add another line to the `<head>` section, referring to a separate JavaScript file containing the code for your inator:

    `<script src="js/noisemaker.js" defer></script>`

To design your inator, create the `noisemaker.js` file; this process is described in [Creating a basic inator](https://github.com/tobyrush/music-inators/wiki/Creating-a-basic-inator).



