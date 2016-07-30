Customizing
===========

## Background Image

All static elements are part of the background image. So, if you wish to change how the map looks, or add any logos or other graphical elements, you should start by making your own background image to replace the one inside the application's "data" folder.

## Template Files

There is really no need to customize the background image from scratch if you stay with the default resolution. There are a few template files available in the repository to get you started:

  * [background-1280x768.pxm](https://github.com/carlosefr/postalcodes/blob/master/graphics/background-1280x768.pxm?raw=true) - The source file for the default background in layered [Pixelmator](http://www.pixelmator.com/) format (Mac).

  * [template-1280x768.pdn](https://github.com/carlosefr/postalcodes/blob/master/graphics/template-1280x768.pdn?raw=true) - A basic background with the three portuguese regions, reference layers and a snow layer for winter time (see below for how to activate snowfall). In [Paint.NET](http://www.getpaint.net/) format (Windows).

  * [template-1280x768.png](https://github.com/carlosefr/postalcodes/blob/master/graphics/template-1280x768.png?raw=true) - The same image as [template-1280x768.pdn](https://github.com/carlosefr/postalcodes/blob/master/graphics/template-1280x768.pdn?raw=true), but flattened into transparent PNG format. It doesn't have any layers, but can be used on every platform.

![transparent.png](https://raw.githubusercontent.com/carlosefr/postalcodes/master/screenshots/transparent.png)

The pieces that compose some of these templates are also available in the source repository. These are larger resolution images, all of them sourced from Wikipedia.

## From Scratch

If you have your own graphics for the maps and wish to use those instead of using one of the template files above, launch the application and press "t". A template screenshot will be written to the current folder. This includes all the postal codes' positions and map regions (mainland and islands), which makes it easier to align your graphics with the points on the map.

![template.png](https://raw.githubusercontent.com/carlosefr/postalcodes/master/screenshots/template.png)

## Screen Size

If you wish to change the screen resolution (eg. to use with a large screen or one with a different aspect ratio), change the following line in the `PostalCodes.pde` file...

```
size(1280, 768, OPENGL);
```

Then place a blank image in the "data" folder with the proper name (`background-WIDTHxHEIGHT.png`) before starting the application and generating the background image template.

The application tries to open the background for a given resolution upon startup, so it must already exist.

## Text and Markers

To change the colors of dynamic elements like the markers, the "explosions" and the various bits of text, modify the `colors.properties` file in the application's "data" folder. All colors are in hex format ("rrggbb") and refer to the following:

Variable | Description
---------|------------
"event_text" | The last event text, in the bottom right corner.
"count_text" | The number of events in the last hour, plus the text that indicates the actual time interval just below it.
"inner_marker" | The center circle of place markers and "explosions"
"outer_marker" | The outer rim of place markers and "explosions."
"place_marker" | The name of the place shown while "exploding."

The "inner_marker" and "outer_marker" colors are also used for the spinning circles in the bottom right corner.

## Snow

![snow.png](https://raw.githubusercontent.com/carlosefr/postalcodes/master/screenshots/snow.png)

It is possible to customize the application for christmas/winter time by activating snow fall. This can be done by pressing 's' while the application is running.

Having snow fall automatically on startup can only be done (presently) by modifying the code, but it's easy: just uncomment the following line in the `PostalCodes.pde` file...

```
// snow = new SnowFall(SNOW_DENSITY);
```