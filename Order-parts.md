# NOTE

**IMPORTANT NOTE:** The instructions in this wiki have been provided by the community. Please make sure you have manually reviewed each design file and understand the purpose of all parts (including _every component in the bill of materials!_) before ordering or you may end up with incorrect, incompatible, or incomplete parts. If you have any questions about what to order, please reach out to me (Scott) over email and I'm more than happy to provide assistance - you can find my email in the commit history of the repo.

Progress is being made towards the [v1.0 milestone](https://github.com/scottbez1/splitflap/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.0), which includes a plan for clear documentation on ordering and construction; however, in the meantime, the design has been changing too frequently to keep this documentation fully up to date, so be warned that there may be inaccuracies, assumptions, or missing details that may limit their usefulness.

# Parts for v0.5/v1.0

Documentation coming soon. Follow the [v1.0 milestone](https://github.com/scottbez1/splitflap/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.0) in the issue tracker for updates.


# Parts for v0.3

(Note 2018-12-01: v0.3 is **not** the latest version of the design, and is not recommended for new builds)

## Laser-cut parts
(Work In Progress)
* Download the stable design files from [Releases](https://github.com/scottbez1/splitflap/releases).
* Go to [Ponoko](https://www.ponoko.com/) and sign up for an account.
* Within your [Ponoko account](https://www.ponoko.com/make) page, click on the "My Factory" tab.
* Click on "Make a new design" and upload the SVG file. 
* Add materials and select the following options when prompted:

| Option        | Selection     |
| --- | --- |
| Material Type | Wood          |
| Material      | MDF - Natural |
| Thickness     | 3.2 mm        |
| Material Size | P2 or P3      |

* Selection of Material Size will be driven by the number of modules you wish to make.
  * P2 will make # modules.
  * P3 will make # modules.
* All orders over $100 receive free shipping, which can be a significant part of the cost.
* First time Ponoko accounts may receive a $20 off discount, though it must be used within 10 days of opening account.

| Item              | Sub-total |
| --- | --- |
| Laser (P2)        | $30.53    |
| Material (P2)     | $5.00     |
| Shipping          | $17.90    |
| Total:            | $53.43    |
| Total w/ discount | $33.43    |

## Hardware & Consumables
(Work In Progress)

| QTY | Description                                                             | Fastenal #       | Sub-total |
| --- | --- | --- | --- |
| 12  | M4x12mm ISO 7380 Hex Drive Button Socket Cap Screw, A2-70 Stainless     | MB2530012A20000  | $1.25     |
| 12  | M4 DIN 934 Finish Hex Nut, A2 Stainless Steel                           | MN2530000A20000  | $0.67     |
|     |                                                                         | Total:           | $1.92     |

## Tools
(COMING SOON)

## PCB/Electronics 
(Work In Progress)

### PCB

* Download the stable design files from [Releases](https://github.com/scottbez1/splitflap/releases)
* Go to [Seeed Studio](https://www.seeedstudio.com/fusion_pcb.html)
* Upload pcb_gerber.zip
* Options will either remain as default, or be automatically populated. 

| Option               | Selection  | Option                              | Selection |
| --- | --- | --- | --- |
| Base Material        | FR-4 TG130 | Minimum Solder Mask Dam             | 0.4 mm    |
| No. of Layers        | 2 layers   | Copper Weight                       | 1 oz.     |
| PCB Dimensions       | 48.0*96.0  | Minimum Drill Hole Size             | 0.3 mm    |
| PCB Quantity         | 10         | Trace Width/Spacing                 | 6/6 mil   |
| No. of Diff. Designs | 1          | Blind or Buried Bias                | No        |
| PCB Thickness        | 1.6        | Plated Half-holes/Castellated Holes | No        |
| PCB Color            | Green      | Impedance Control                   | No        |
| Surface Finish       | HASL       |                                     |           |

* Selecting a quantity of 10 is ideal on a per part basis. The per unit cost jumps when selecting 15 or more, and this per unit price won't be reached again until when ordering 1000 units.
* Add item to your cart and proceed to checkout. You will need to log in or create an account.
* DHL is a good balance of price and shipping time.
* Each board will make one controller or two sensor boards. 

| Item     | Sub-total |
| --- | --- |
| PCB      | $4.90     |
| Shipping | $22.68    |
| Total:   | $27.58    |

### Controller Board 

|QTY|Description          |Digikey #       |Sub-total|
| --- | --- | --- | --- |
|2  |100uF Capacitor      |P5193-ND        |$0.72    | 
|1  |0.1uF Capacitor      |BC2665CT-ND     |$0.18    | 
|1  |Power Jack for 12V	  |CP-202A-ND      |$0.60    |
|1  |Yellow LED           |732-5010-ND     |$0.17    |
|1  |Green LED            |732-5008-ND     |$0.15    |
|2  |Expansion Connector  |S9170-ND        |$0.80    |
|4  |Motor Connector      |455-2270-ND     |$1.00    |
|5  |Pin Header           |S1012EC-04-ND   |$0.75    |
|1  |2.2k Resistor        |CF14JT2K20CT-ND |$0.10    |
|4  |47k Resistor         |CF14JT47K0CT-ND |$0.40    |
|1  |1k Resistor          |CF14JT1K00CT-ND |$0.10    |
|1  |470 Resistor         |CF14JT470RCT-ND |$0.10    |
|1  |Pin Connector        |S7106-ND        |$0.62    |
|2  |MIC5842              |576-1309-ND     |$5.70    |
|1  |74HC165              |296-8251-5-ND   |$0.48    |
|4  |RGB LED              |1528-1104-ND    |$1.80    |
|   |                     |Total:          |$13.67   |

### Sensor Board

|QTY|Description          |Digikey #       |Sub-total|
| --- | --- | --- | --- |
|1  |Pin Header           |S1112EC-03-ND   |$0.18    |
|1  |220 Resistor         |CF14JT220RCT-ND |$0.10    |
|1  |GP2S60 Photo Sensor  |425-1097-1-ND   |$0.93    |
|   |                     |Total:          |$1.21    |