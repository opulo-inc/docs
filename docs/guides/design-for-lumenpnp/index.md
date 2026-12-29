# Design for LumenPnP

While the LumenPnP is capable of populating the vast majority of PCBs, there are general design guidelines that will help make population as smooth and automated as possible.

All machine capabilities can also be found in the LumenPnP v4.2 [datasheet](https://cdn.shopify.com/s/files/1/0570/4256/7355/files/Brochure_v4.2.pdf?v=1795030304).

Also be sure to check out the page for [Setting Up An SMT Line](https://www.opulo.io/pages/set-up) or [Hardware.cafe](https://hardware.cafe/) for information and resources for midscale manufacturing.

## Components

The LumenPnP can support up to 50 automated 8mm or 12mm feeders. This means you can have **up to 50 unique components in feeders** provided they come in 8mm and 12mm tape. The 16mm and 24mm feeders use up two feeder slots. When using strip feeders along with our powered feeders, it's possible to populate up to **79 unique components** on one machine.

LumenPnP v4 Component Support:

- Minimum part size: **0402**
- Minimum lead pitch: **0.4mm**
- Max part weight: **25 grams** (N75 Nozzle tip)
- Max part height: **20mm**
- Down to **BGA 0.35mm** pitch
- Powered/Automated feeders: **8mm**, **12mm**, **16mm**, and **24mm** tape width
- Strip feeders: **8mm**, **12mm**, **16mm**, **24mm**, and **32mm** tape widths, with an **adjustable strip feeder** for anything larger than 32mm

LumenPnP v3 Component Support:

- Minimum part size: **0402**
- Minimum lead pitch: **0.4mm**
- Max part weight: **25 grams** (N75 Nozzle tip)
- Max part height: **20mm**
- Down to **BGA 0.8mm** pitch
- Powered/Automated feeders: **8mm**, **12mm**, **16mm**, and **24mm** tape width
- Strip feeders: **8mm**, **12mm**, **16mm**, **24mm**, and **32mm** tape widths, with an **adjustable strip feeder** for anything larger than 32mm

While it's impossible to list every IC and component package that the LumenPnP is able to populate, the dimensions above are good guidelines for checking a specific package for your version of the LumenPnP.

## PCB

The largest PCB depends on how many Build Plates are mounted on your machine. For the LumenPnP v4.2:

| Setup | Maximum PCB Size | Long, Narrow PCBs |
| --- | --- | --- |
| Two Build Plates (stock) | **315mm x 270mm** | 390mm x 185mm |
| Three Build Plates | **315mm x 325mm** | 390mm x 240mm |

A third Build Plate covers the back feeder rail, so only the 25 slots on the front rail can be used with it. If you are panelizing your PCB, the finished panel needs to fit these dimensions too. You can check how your board and feeders fit together with the [layout tool](https://config.opulo.io).

On a LumenPnP v4.0 or v4.1, the bottom camera sits in the middle of the staging plate, so the limits are smaller: 240mm x 150mm or 390mm x 120mm with the stock plates, and 390mm x 210mm with a third staging plate.

It's also important to make sure that your PCB has [fiducials](https://en.wikipedia.org/wiki/Fiducial_marker#Printed_circuit_boards) to allow the LumenPnP to find your PCB in space for accurate population. We recommend using a **1mm diameter fiducial with at least a 2mm diameter soldermask opening**. This gives OpenPnP an easier time identifying the fiducial with machine vision. In KiCAD, this footprint is called `Fiducial:Fiducial_1mm_Mask2mm`.

We recommend adding **three fiducials** located at the **outside edges** of your board, ideally as far away from each other as possible. The farther at the edges you place them, the more accurate the fiducial calibration should be.

### Panelizing

Putting multiple boards into a **panel** of boards can help increase efficiency when using a pick and place machine by reducing the number of times you need to run a job. [KiKit](https://github.com/yaqwsx/KiKit) is a great tool for automatically panelizing your KiCAD PCBs, but it's possible to do it [manually as well](https://youtu.be/JMQgIM53zQM?si=e1Lw3Dab6k9kS6iE&t=6).

### Double Sided PCBs

The LumenPnP is capable of populating double-sided PCBs. There are a few things to consider if you'd like to do this:

- When populating the first side of the PCB, be sure to use **higher temperature solder paste**. After reflow, when stenciling the second side of the PCB, use a **lower temperature solder paste**. When reflowing for the second time at a lower temperature, the first side will not liquify and the parts will stay soldered on. It is possible to do this with one type of solder paste, but you're relying on only surface tension to retain the parts on the first side.
- All PCB mounting features used on the LumenPnP will have to accommodate components on the back side. When populating the second side of your board, the universal PCB mounting fixtures will have to be placed strategically as to not interfere with components already mounted on the first side of the board. Your stenciling solution, and reflow oven will also have to account for these parts already being populated.

### Mounting Requirements

If you are not using Opulo’s PCB mounting brackets and instead use a custom or third-party solution, ensure that the top surface of your PCB is level with the top surface of the datum board. This reference height is 10 mm above the top surface of the staging plate.

When designing a custom mount, remember to account for the thickness of the PCB itself so the finished assembly places the top surface at the correct height. For example, if your PCB is 1.6 mm thick, the bottom of the PCB should sit 8.4 mm above the staging plate to ensure the top surface aligns at 10 mm.

Any alternative design must maintain this height to ensure proper operation because that is the focal plane height.
