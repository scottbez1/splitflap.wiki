There are two primary electronics components: the home-position sensor board and the controller/driver. Both of these circuits are laid out on a single PCB design so that with an order of identical boards you can construct either sensors or controllers depending on which components you solder up.

This is what the final products look like:
TODO: 2016-04-28 01.18.16.jpg

On the bottom you can see a board built as a controller, which has a USB port, ATMega32U4 microcontroller, motor drivers, and connectors, and at the top you can see a board built as a home-position sensor, which has an IR reflectance sensor and mounts to the side of a flap module.

If you remove the flap spool you can get a better view of the sensor module:
TODO: 2016-05-01 21.05.48.jpg

The IR reflectance sensor is the tiny black square in the bottom left corner of the board, and is positioned to line up with a hole in the flap gear. If you look carefully, you may also notice that the mounting holes in the wall of the flap module are actually slots rather than holes (you can see part of the slot below the sensor mounting bolt in the photo above). Those slots allow the board position to be adjusted vertically to fine tune the flap position that the sensor detects as "home" when the spool rotates.

**IMPORTANT NOTE: ** The hole in the flap gear currently (as of 6/2/2016) does not exist in the 3d/lasercut model -- see [Issue 9](https://github.com/scottbez1/splitflap/issues/9). To correct for this, it's easy enough to drill a hole yourself:
TODO:
2016-01-15 23.11.03.jpg
2016-01-15 23.11.35.jpg
2016-01-15 23.14.41.jpg

As a final step when drilling the detection hole manually, I had to color the inside walls of the hole with black marker to make sure the sensor detected it properly:
TODO: 2016-01-15 23.23.51.jpg

# Building a sensor board
The main component of the sensor board is the surface mount GP2S60. It's pretty tiny, so if you haven't done much surface mount soldering before I would suggest jumping ahead and starting with soldering the connector and resistor first to get warmed up.

The GP2S60 is a 4-pin SMD component and polarity is important. You'll notice that there are circle and square marking on the back of it -- when the component is in place, each of those symbols should lie directly above the corresponding symbol on the PCB:
TODO: image

When you've aligned the sensor, use tweezers to hold it in place while soldering each of the 4 corners in turn, making sure not to bridge any of the pins:
TODO: image

Next is the current-limiting resistor (limits the current flowing through the IR LED built into the GP2S60). It's an 0805 SMD component and polarity doesn't matter, so it should be easier to solder:
TODO: image

Finally, we'll solder the right-angle 0.1" pin headers in place. HOWEVER, since we want the completed board to lay flush against the module wall, we'll solder these a bit unusually, from the top rather than the bottom... First, though, you need to trim the short end of pins so that nothing extends past the bottom of the board:
TODO: take photo of this

Then, solder each pin from the **top** side of the board, being careful not to use so much solder that it comes out the bottom.
TODO: 2016-04-16 01.30.20.jpg (cropped)

# Building a controller board
TODO