# QUINEX — Retrospective Design Journal

These notes follow the design stages using the current project files. The times are rounded retrospective estimates, since I did not log every original session. Images show the current design.

## Design note #01: Idea and rough plan

I wanted a six-port switch I could actually use at home. My friends talk about networking a lot and I thought building my own one would be more fun than just buying another box. The plan was a four-layer PCB and a case that works on a desk or on DIN 35 mm. Simple idea on paper. Six big sockets made it less simple pretty fast.



**Estimated time:** 30 minutes.

![Finished digital assembly](docs/renders/enclosure-studio.png)


## Design note #02: Choosing the main parts

I settled on the RTL8370N-VB-CG, RJ45 sockets with magnetics, a DC jack and two regulators for the lower rails. The part names and footprints ended up in the editable schematic and BOM. I had to keep the mechanical size in mind too, because six sockets are not exactly tiny.

The important thing here was matching the electrical job of each part to its footprint and physical size. The switch and the sockets set most of the board's shape before routing even started.

**Estimated time:** 1 hour.

![RTL8370N section of the schematic](assets/journal/switch-controller.svg)


## Design note #03: Schematic: DC jack and 5 V input

DC1 and the 5 V net came first. This was one of the easy schematic bits: the jack has a pretty clear job. I mainly followed where 5 V and ground went before adding the converters. The jack symbol was quick; checking the supply path mattered more.

**Estimated time:** 30 minutes.

![DC input and 5 V net](assets/journal/dc-input.svg)


## Design note #04: Schematic: 3.3 V buck

The AP63201WU section was a different story. I added L5, the input and output capacitors and the feedback resistors for 3.3 V. I checked SW, BST and FB against the actual connections because a regulator can look completely normal on the page while one tiny wire ruins the whole rail.

This was the part where I slowed down. The feedback network is small but it decides what voltage the switch gets.

**Estimated time:** 1.5 hours.

![3.3 V buck schematic](assets/journal/regulator-3v3.svg)


## Design note #05: Schematic: 1.1 V buck

Then came the AP63301WU for 1.1 V. The block looks a bit like the 3.3 V supply, which makes it tempting to copy everything and move on. I kept its inductor, capacitors and feedback values separate so the two rails would not quietly become the same circuit. I checked the component values and net names separately.

**Estimated time:** 1.5 hours.

![1.1 V buck schematic](assets/journal/regulator-1v1.svg)


## Design note #06: Schematic: regulator review

I went back over the power sections, including the bootstrap capacitor connection and feedback paths. The current schematic is the result of that review. Little power-stage details took way more attention than their size on the page suggests.

The 3.3 V bootstrap capacitor needed to sit between SW and BST. I changed the connection in the schematic and checked it again with the feedback network.

**Estimated time:** 30 minutes.

![Reviewed 3.3 V regulator connections](assets/journal/regulator-3v3.svg)


## Design note #07: Schematic: RTL8370N power and port nets

U1 is the RTL8370N-VB-CG and it has a lot of pins. I connected the supplies and named the MDI pairs, LED lines and port nets instead of dragging wires across half the sheet. This one was harder mostly because of the amount of repeated detail. One typo in a port name could send me looking in the wrong place later.

**Estimated time:** 1.5 hours.

![RTL8370N supply and port nets](assets/journal/switch-controller.svg)


## Design note #08: Schematic: 25 MHz clock

I added the 25 MHz crystal and its nearby connections. The drawing itself was quick compared with the six Ethernet ports. Still, the clock is not really a place to freestyle: if the switch cannot get its clock, the rest of the board can be perfect and it still will not start.

**Estimated time:** 30 minutes.

![25 MHz clock section](assets/journal/clock.svg)


## Design note #09: Schematic: RJ45 connectors, first group

I added the first group of HR911130A connectors and mapped their Ethernet pairs to the matching port nets. The integrated magnetics are why these are not just generic eight-pin connectors.

This group introduced the pattern for the repeated sockets. I followed the pair names from the switch to the magnetics instead of treating every RJ45 symbol as interchangeable.

**Estimated time:** 1.5 hours.

![First RJ45 connector group](assets/journal/rj45-ports-top.svg)


## Design note #10: Schematic: remaining RJ45 ports and LEDs

After the first connector group, the other RJ45 blocks were quicker. Same idea, different port number. The annoying part was checking that the MDI and LED labels followed the right socket. Copying a wrong label five times would be very efficient, just not in a good way.

**Estimated time:** 1.5 hours.

![RJ45 ports and LED nets](assets/journal/rj45-ports-middle.svg)


## Design note #11: Schematic: final connection pass

I reviewed the current schematic as a whole: power, clock, switch and six ports. I checked the power labels, clock nets and repeated port names together.



**Estimated time:** 30 minutes.

![Complete schematic](assets/schematic/QuinexPCB.svg)


## Design note #12: PCB: outline and mounting holes

I set the board outline to about 90.75 by 65 mm and planned the mounting holes. The outline itself was easy to draw, but it affects everything around it: the connector openings, case supports and fasteners. Changing it later would also mean changing the case.

The image shows only Edge.Cuts from KiCad. The mounting holes are in the editable PCB file.

**Estimated time:** 1 hour.

![PCB Edge.Cuts outline](assets/journal/pcb-outline.svg)


## Design note #13: PCB: RJ45 row placement

I lined up the five front-facing RJ45 sockets and placed the other one for the case layout. This was a bit of a puzzle because the row had to look straight, clear the board edge and still be reachable with the lid on. Big through-hole connectors do not politely move out of the way.

**Estimated time:** 1 hour.

![Front RJ45 row in KiCad](assets/journal/pcb-rj45-row.svg)


## Design note #14: PCB: switch and clock placement

I placed U1 and X1 on the board and kept the clock section close to the switch. This was the point where the huge schematic started looking like an actual board.

U1 and X1 are shown in the current layout. Keeping the clock parts near the switch made more sense than placing them wherever a gap appeared.

**Estimated time:** 1 hour.

![Switch and crystal placement](assets/journal/pcb-switch-area.svg)


## Design note #15: PCB: regulators and DC input placement

I placed the two buck sections and DC jack around the rest of the board. The input, inductors and capacitors had to fit without getting in the way of the RJ45 footprints or the case opening.

The regulators and jack had to fit around the large connector footprints. This is placement only; the routing work has its own entries below.

**Estimated time:** 1 hour.

![Power parts and DC jack placement](assets/journal/pcb-power-area.svg)


## Design note #16: PCB: small parts and 3D footprint check

I placed the smaller parts and checked the PCB in 3D. Some imported 3D models sat too low or looked offset from the PCB. I adjusted their model placement so the connector bodies matched the board surface better. The electrical footprints and pads stay put; moving a model just to make a render pretty would not fix a bad footprint. The 3D view was useful here, even if it did expose more stuff to fix.

**Estimated time:** 1 hour.

![Populated PCB 3D view](docs/renders/pcb-top.png)


## Design note #17: Routing: F.Cu

F.Cu was the busy routing pass. There are loads of signals leaving the switch, so this needed more patience than drawing one wide power trace. I worked around the dense U1 area and checked the current top-layer export afterwards. It started to look like a real PCB here, finally.

**Estimated time:** 2 hours.

![Top copper routing](assets/routing-f-cu.svg)


## Design note #18: Routing: B.Cu

I finished the remaining routes on B.Cu and checked how they met the vias and through-hole parts. This side was easier to read once the top was already mostly sorted, but it was still possible to miss a connection by only staring at the front of the board. I checked the rear connections separately from the top.

**Estimated time:** 2 hours.

![Bottom copper routing](assets/routing-b-cu.svg)


## Design note #19: PCB: review and exports

I reviewed the layout and generated the current PCB images and production output. The repo includes the editable KiCad project plus a production ZIP, BOM and placement-related files. I compared the exports with the current editable PCB before putting them in the repo.



**Estimated time:** 1 hour.

![Rear PCB render](docs/renders/pcb-rear.png)


## Design note #20: CAD: desk enclosure

I built the desk case around the actual board, not just its outline. The PCB needs supports, the RJ45 row needs openings and the DC jack needs room for a plug. This part was fun because it finally looked like a device, but fitting six sockets without trapping them inside the plastic took a few checks.

**Estimated time:** 1.5 hours.

![Desk enclosure assembly](assets/case-assembly.png)


## Design note #21: CAD: removable DIN mount

I made the DIN 35 mm mount removable. The same case can then sit on a desk without a rail clip sticking out for no reason. This was a nicer mechanical problem than the pin jungle in the schematic: the pieces either fit together in CAD or they obviously do not.

**Estimated time:** 1.5 hours.

![Enclosure and removable DIN mount](docs/renders/enclosure-studio.png)


## Design note #22: CAD and PCB presentation

I exported the assembly STEP, kept the editable Fusion design and made PCB/case renders for the README. I checked that the images show the current connector positions rather than an older 3D view.



**Estimated time:** 1 hour.

![PCB and CAD render](docs/renders/pcb-front.png)


## Design note #23: BOM and order cost

Some originally listed power parts were backordered, so I checked in-stock alternatives against the schematic and footprint. I then matched the electronic BOM to the LCSC cart and kept the PCB quote separate. This was not the exciting bit, but it matters if someone wants to know what they actually have to buy. A resistor can cost almost nothing on one board and still come in a pack of 100. My wallet noticed the difference.

**Estimated time:** 1.5 hours.

![LCSC checkout image](assets/costs/lcsc-checkout-2026-11-27.png)


## Design note #24: Repository and manufacturing files

I uploaded the editable KiCad/CAD sources, images, BOM and production files. The source and manufacturing exports are both in the repo. I checked that the production folder contained the ZIP, BOM, designators, netlist and positions files.



**Estimated time:** 30 minutes.

![Current PCB render](docs/renders/pcb-top.png)
