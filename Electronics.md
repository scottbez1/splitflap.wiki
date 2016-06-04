There are two custom electronics components: the home-position sensor board and the controller/driver board. 

But even though there are two separate circuits, they're both laid out on a *single PCB design*. This way you can order a bunch of identical boards (to save money) and build each into either a sensor or controller board depending which components you solder up.

Here's 4 identical PCBs:

<img src="images/electronics/pcbs.jpg" width="320" alt="empty custom PCBs" />

Each flap module needs 1 sensor board, and up to 4 flap modules can share a single controller board. This is what a single sensor and controller board look like when hooked up:

<img src="images/electronics/completedInstalled.jpg" height="320" alt="completed electronics boards" />

At the bottom you can see the controller board, and near the top you can see the home-position sensor mounted to the inner side of the flap module.

Here's a better view of just the sensor module:

<img src="images/electronics/sensorBoard.jpg" height="320" alt="sensor module installed" />

The IR reflectance sensor (tiny black dot in the bottom left of the board) lines up with a hole in the flap gear and detects each time the spool does a full rotation past the "home" position. It's mounted to the module using 2 bolts with vertical slots that let you manually fine-tune its alignment.

**IMPORTANT NOTE:** The hole in the flap gear currently (as of 6/2/2016) doesn't exist in the 3d/lasercut model -- see [Issue 9](https://github.com/scottbez1/splitflap/issues/9). So until that's resolved, you'll need to drill the hole yourself:

<img src="images/electronics/gearHole1.jpg" height="320" alt="center punch hole location" />
<img src="images/electronics/gearHole2.jpg" height="320" alt="center punch hole location" />
<img src="images/electronics/gearHole3.jpg" height="320" alt="drill hole" />

As a final step when drilling the hole manually, I had to darken the inner walls of the hole with black marker to make sure the sensor detected it properly:

<img src="images/electronics/gearHole4.jpg" height="320" alt="hole colored in with black marker" />

# Building a sensor board
The main component of the sensor board is the surface mount GP2S60. It's pretty tiny, so if you haven't done much surface mount soldering before I would suggest jumping ahead and starting with soldering the connector and resistor first to get warmed up.

The GP2S60 is a 4-pin SMD component and polarity is important. You'll notice that there are circle and square markings on the back of it -- when the component is in place, each of those symbols should lie directly above the corresponding symbol on the PCB:

<img src="images/electronics/gp2s60Symbols.jpg" height="320" alt="symbols on the GP2S60 match PCB silkscreen symbols" />

When you've aligned the sensor in the right orientation, use tweezers to hold it in place while soldering each of the 4 corners in turn, making sure not to bridge any of the pins:

<img src="images/electronics/gp2s60Soldered.jpg" height="320" alt="GP2S60 soldered in place" />

Next is the current-limiting resistor. It's a larger 0805 SMD component and polarity doesn't matter, so it should be a bit easier to solder:

<img src="images/electronics/resistorSoldered.jpg" height="320" alt="resistor soldered in place" />

Finally, we'll solder the right-angle pin headers. HOWEVER, it's important that the pins don't extend through the bottom of the board, so you need to trim them really short and actually want to solder them from the top side of the PCB rather than the bottom!

<img src="images/electronics/connector.jpg" height="320" alt="connector soldered from the TOP side!" />

(If those pins extended past the bottom of the board they would prevent it from sitting flush against the side of the flap module)

# Building a controller board
TODO

