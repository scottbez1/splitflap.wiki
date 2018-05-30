There are two custom electronics components: the home-position sensor board and the controller/driver board. 

But even though there are two separate circuits, they're both laid out on a *single PCB design*. This way you can order a bunch of identical boards (to save money) and build each into either a sensor or controller board depending which components you solder up. The PCB can act as either as a single controller board, or 2 sensor boards if you split it down the middle.

<img src="images/electronics/pcbSplit.jpg" height="320" alt="PCB split into 2 sensor boards" />

Each flap module needs 1 sensor board, and up to 4 flap modules can share a single controller board. This is what a single controller and sensor board look like when hooked together:

<img src="images/electronics/controllerAndSensor.jpg" height="320" alt="completed electronics boards" />

The IR reflectance sensor on the sensor board lines up with a hole in the flap spool and detects each time the spool does a full rotation past the "home" position. It's mounted to the module using 2 bolts with slots that let you manually fine-tune its alignment.

# Building a sensor board
The main component of the sensor board is the surface mount GP2S60. It's pretty tiny, so you may want to brush up on your surface-mount soldering technique if you haven't done it in a while.

The GP2S60 is a 4-pin SMD component and polarity is important. You'll notice that there are circle and square markings on the back of it -- when the component is in place, each of those symbols should lie directly above the corresponding symbol on the PCB:

<img src="images/electronics/sensor1.png" height="320" alt="symbols on the GP2S60 match PCB silkscreen symbols" />

When you've aligned the sensor in the right orientation, use tweezers to hold it in place while soldering each of the 4 corners in turn, making sure not to bridge any of the pins:

<img src="images/electronics/sensor2.png" height="320" alt="GP2S60 soldered in place" />

Next is the current-limiting resistor. *Note:* since the sensor board must be able to sit flat against the enclosure wall, the through-hole components MUST be soldered unconventionally from the TOP rather than the bottom of the board (see photo). Leads should be trimmed before soldering to ensure they don't stick out the bottom.

<img src="images/electronics/sensor3.png" height="320" alt="soldering the resistor" />

Finally, we'll solder the right-angle pin headers. Just like with the resistor, it's important that the pins don't extend through the bottom of the board, so you need to trim them really short and solder them from the top side.

<img src="images/electronics/sensor4.png" height="320" alt="trimming connector leads" />

<img src="images/electronics/sensor5.png" height="320" alt="soldering the connector" />

# Building a controller board
The controller board plugs into an Arduino like a shield, and has 4 motor outputs and 4 sensor inputs.

<img src="images/electronics/shield.gif" alt="animation of controller being plugged into an Arduino" />

Here's what everything on the controller board is for:

<img src="images/electronics/controllerLabeled.jpg" alt="the components of the controller board" />

The controller board also has an expansion connector, which allows another controller board to be connected for 4 additional outputs/inputs, and another controller can be chained to that board for still another 4 more outputs/inputs, making a total of 12 modules controllable from a single Arduino.

When chaining controller boards, they're built in 3 slightly different variants - the "A" design plugs into the Arduino directly and can optionally have a "B" design connected via its expansion port. Likewise, the "B" design can optionally have a "C" design connected via the expansion port.

<img src="images/electronics/controllerVariants.jpg" alt="controller board variants" />

The main difference between the boards is which connectors are populated.
- The "A" design is the only one with components soldered to the underside (the pin headers that plug into the Arduino) and it lacks the "Expansion in" connector of the B/C designs. It also has a motor power input connector.
- The "B" design has both an "Expansion in" and "Expansion out" connector, but does not have a power input connector (motor power is provided via the expansion ribbon cable). It also omits the larger 100uF filter capacitor on the 5V logic line, since it would likely be redundant with the one on the "A" board
- The "C" design is identical to the "B" design, but lacks the "Expansion out" connector since it's the end of the chain.