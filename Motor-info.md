To keep the cost down, this design uses the widely available 28byj-48 geared stepper motors. These are super cheap and easy to find, and also don't require an expensive stepper motor driver! The [unipolar](https://en.wikipedia.org/wiki/Stepper_motor#Unipolar_motors) design and low current draw mean they can be driven by a simple ULN2003 darlington array.

However, there are actually _a number of different motor configurations_ that all go by the exact same "28byj-48" model number! Graham Wideman has posted a [bunch of detailed notes](http://web.archive.org/web/20180528105141/http://grahamwideman.wikispaces.com/Motors-+28BYJ-48+Stepper+motor+notes) on these motors which are worth a read, and my own notes are below.

I originally used the most common 5V variety, but later switched to a 12V version which seems to have better torque.

| Model    | Voltage | Steps/Rev | Measured Coil Resistance | Source |
|----------|---------|-----------|--------------------------|--------|
| 28byj-48 | 5V      | 2037.8864 | 27Ω                      | [AliExpress](http://www.aliexpress.com/item/Smart-Electronics-28BYJ-48-5V-4-Phase-DC-Gear-Stepper-Motor-ULN2003-Driver-Board-for-Arduino/32314913056.html) |
| 28byj-48 | 12V     | 2048      | 71Ω                      | [AliExpress](http://www.aliexpress.com/item/28BYJ-48-Valve-Gear-Stepper-Motor-DC-12V-4-Phase-Step-Motor-Reduction/32294279570.html) |

(When ordering parts, please see the [Ordering Splitflap](https://paper.dropbox.com/doc/Ordering-Splitflap-v0.5v0.6--BBI3CicsM~NHdb9FflcqYGKtAg-iCwwMo0hRkkAlwdutccWf) document for the most up-to-date recommended sources)

The difference in internal gear ratio was particularly surprising to me, but after doing a number of full-revolution tests I'm fairly certain that the difference is accurate. It's also worth noting that although the product photo for the 12V model showed a [different, 4-hole mounting bracket](http://g01.a.alicdn.com/kf/HTB18za0KFXXXXaJXXXXq6xXFXXXd/-28BYJ-48-Valve-Gear-Stepper-Motor-DC-12V-4-Phase-Step-Motor-Reduction.jpg), the motors I actually received had the normal 2-hole mounting bracket. I'm not sure whether this discrepancy is typical.

<img src="images/motors5v12v.jpg" width="320" alt="5V and 12V motors side by side" />

