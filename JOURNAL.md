# QUINEX design journal

These notes reconstruct the design stages from the project files. I did not log the original sessions hour by hour. The rounded durations below are rough retrospective estimates, not tracked time. The entries below describe what appears in the finished design; they are not timestamped progress reports. Each note includes a relevant image of the current design. The images are references, not screenshots captured during the older session.

## Design note #01: Idea and rough plan

I wanted a six-port switch I could actually use at home. My friends talk about networking a lot and I thought building my own one would be more fun than just buying another box. The plan was a four-layer PCB and a case that works on a desk or on DIN 35 mm. Simple idea on paper. Six big sockets made it less simple pretty fast.

The image is the finished digital assembly, just to show what the idea turned into.

**Estimated time:** 30 minutes.

![Current-design reference for note 01](docs/renders/enclosure-studio.png)


## Design note #02: Choosing the main parts

I settled on the RTL8370N-VB-CG, RJ45 sockets with magnetics, a DC jack and two regulators for the lower rails. The part names and footprints ended up in the editable schematic and BOM. I had to keep the mechanical size in mind too, because six sockets are not exactly tiny.

The important thing here was matching the electrical job of each part to its footprint and physical size. The switch and the sockets set most of the board's shape before routing even started.

**Estimated time:** 1 hour.

![Current-design reference for note 02](assets/journal/switch-controller.svg)


## Design note #03: Schematic: DC jack and 5 V input

DC1 and the 5 V net came first. This was one of the easy schematic bits: the jack has a pretty clear job. I mainly followed where 5 V and ground went before adding the converters. No need to pretend drawing one jack was an epic boss fight.

**Estimated time:** 30 minutes.

![Current-design reference for note 03](assets/journal/dc-input.svg)


## Design note #04: Schematic: 3.3 V buck

The AP63201WU section was a different story. I added L5, the input and output capacitors and the feedback resistors for 3.3 V. I checked SW, BST and FB against the actual connections because a regulator can look completely normal on the page while one tiny wire ruins the whole rail.

This was the part where I slowed down. The feedback network is small but it decides what voltage the switch gets.

**Estimated time:** 1.5 hours.

![Current-design reference for note 04](assets/journal/regulator-3v3.svg)


## Design note #05: Schematic: 1.1 V buck

Then came the AP63301WU for 1.1 V. The block looks a bit like the 3.3 V supply, which makes it tempting to copy everything and move on. I kept its inductor, capacitors and feedback values separate so the two rails would not quietly become the same circuit. That would be a pretty cursed shortcut.

**Estimated time:** 1.5 hours.

![Current-design reference for note 05](assets/journal/regulator-1v1.svg)


## Design note #06: Schematic: regulator review

I went back over the power sections, including the bootstrap capacitor connection and feedback paths. The current schematic is the result of that review. Little power-stage details took way more attention than their size on the page suggests.

The current schematic shows the corrected regulator connections. This note is about reviewing those nodes, not a claim that I measured a working supply on a real board.

**Estimated time:** 30 minutes.

![Current-design reference for note 06](assets/journal/regulator-3v3.svg)


## Design note #07: Schematic: RTL8370N power and port nets

U1 is the RTL8370N-VB-CG and it has a lot of pins. I connected the supplies and named the MDI pairs, LED lines and port nets instead of dragging wires across half the sheet. This one was harder mostly because of the amount of repeated detail. One typo in a port name could send me looking in the wrong place later.

**Estimated time:** 1.5 hours.

![Current-design reference for note 07](assets/journal/switch-controller.svg)


## Design note #08: Schematic: 25 MHz clock

I added the 25 MHz crystal and its nearby connections. The drawing itself was quick compared with the six Ethernet ports. Still, the clock is not really a place to freestyle: if the switch cannot get its clock, the rest of the board can be perfect and it still will not start.

**Estimated time:** 30 minutes.

![Current-design reference for note 08](assets/journal/clock.svg)


## Design note #09: Schematic: RJ45 connectors, first group

I added the first group of HR911130A connectors and mapped their Ethernet pairs to the matching port nets. The integrated magnetics are why these are not just generic eight-pin connectors.

This group introduced the pattern for the repeated sockets. I followed the pair names from the switch to the magnetics instead of treating every RJ45 symbol as interchangeable.

**Estimated time:** 1.5 hours.

![Current-design reference for note 09](assets/journal/rj45-ports-top.svg)


## Design note #10: Schematic: remaining RJ45 ports and LEDs

After the first connector group, the other RJ45 blocks were quicker. Same idea, different port number. The annoying part was checking that the MDI and LED labels followed the right socket. Copying a wrong label five times would be very efficient, just not in a good way.

**Estimated time:** 1.5 hours.

![Current-design reference for note 10](assets/journal/rj45-ports-middle.svg)


## Design note #11: Schematic: final connection pass

I reviewed the current schematic as a whole: power, clock, switch and six ports. This is a review of the digital design, not a claim that the physical board has been tested.

This is a whole-sheet reference for the final schematic review. It does not show how the page looked during the original session.

**Estimated time:** 30 minutes.

![Current-design reference for note 11](assets/schematic/QuinexPCB.svg)


## Design note #12: PCB: outline and mounting holes

I set the board outline to about 90.75 by 65 mm and planned the mounting holes. The outline itself was easy to draw, but it affects everything around it: the connector openings, case supports and fasteners. If I change it later the enclosure gets homework too.

The image shows only Edge.Cuts from KiCad. The mounting holes are in the editable PCB file.

**Estimated time:** 1 hour.

![Current Edge.Cuts outline from KiCad](assets/journal/pcb-outline.svg)


## Design note #13: PCB: RJ45 row placement

I lined up the five front-facing RJ45 sockets and placed the other one for the case layout. This was a bit of a puzzle because the row had to look straight, clear the board edge and still be reachable with the lid on. Big through-hole connectors do not politely move out of the way.

**Estimated time:** 1 hour.

![Current-design reference for note 13](assets/journal/pcb-rj45-row.svg)


## Design note #14: PCB: switch and clock placement

I placed U1 and X1 on the board and kept the clock section close to the switch. This was the point where the huge schematic started looking like an actual board.

U1 and X1 are shown in the current layout. Keeping the clock parts near the switch made more sense than placing them wherever a gap appeared.

**Estimated time:** 1 hour.

![Current-design reference for note 14](assets/journal/pcb-switch-area.svg)


## Design note #15: PCB: regulators and DC input placement

I placed the two buck sections and DC jack around the rest of the board. The input, inductors and capacitors had to fit without getting in the way of the RJ45 footprints or the case opening.

The regulators and jack had to fit around the large connector footprints. This is placement only; the routing work has its own entries below.

**Estimated time:** 1 hour.

![Current-design reference for note 15](assets/journal/pcb-power-area.svg)


## Design note #16: PCB: small parts and 3D footprint check

I placed the smaller parts and checked the PCB in 3D. A few imported models needed alignment so the bodies sat where the real components should. The electrical footprints and pads stay put; moving a model just to make a render pretty would not fix a bad footprint. The 3D view was useful here, even if it did expose more stuff to fix.

**Estimated time:** 1 hour.

![Current-design reference for note 16](docs/renders/pcb-top.png)


## Design note #17: Routing: F.Cu

F.Cu was the busy routing pass. There are loads of signals leaving the switch, so this needed more patience than drawing one wide power trace. I worked around the dense U1 area and checked the current top-layer export afterwards. It started to look like a real PCB here, finally.

**Estimated time:** 2 hours.

![Current-design reference for note 17](assets/routing-f-cu.svg)


## Design note #18: Routing: B.Cu

I finished the remaining routes on B.Cu and checked how they met the vias and through-hole parts. This side was easier to read once the top was already mostly sorted, but it was still possible to miss a connection by only staring at the front of the board. The back is not a magical empty layer sadly.

**Estimated time:** 2 hours.

![Current-design reference for note 18](assets/routing-b-cu.svg)


## Design note #19: PCB: review and exports

I reviewed the layout and generated the current PCB images and production output. The repo includes the editable KiCad project plus a production ZIP, BOM and placement-related files. These are digital design outputs, not proof of a built board.

The PCB export and render show the current revision. Manufacturing files should always be regenerated if the board source changes later.

**Estimated time:** 1 hour.

![Current-design reference for note 19](docs/renders/pcb-rear.png)


## Design note #20: CAD: desk enclosure

I built the desk case around the actual board, not just its outline. The PCB needs supports, the RJ45 row needs openings and the DC jack needs room for a plug. This part was fun because it finally looked like a device, but fitting six sockets without trapping them inside the plastic took a few checks.

**Estimated time:** 1.5 hours.

![Current-design reference for note 20](assets/case-assembly.png)


## Design note #21: CAD: removable DIN mount

I made the DIN 35 mm mount removable. The same case can then sit on a desk without a rail clip sticking out for no reason. This was a nicer mechanical problem than the pin jungle in the schematic: the pieces either fit together in CAD or they obviously do not.

**Estimated time:** 1.5 hours.

![Current-design reference for note 21](docs/renders/enclosure-studio.png)


## Design note #22: CAD and PCB presentation

I exported the assembly STEP, kept the editable Fusion design and made PCB/case renders for the README. I checked that the images show the current connector positions rather than an older 3D view.

These renders are presentation material made from the current CAD and PCB. They are useful for explaining the project, but they are not build photos.

**Estimated time:** 1 hour.

![Current-design reference for note 22](docs/renders/pcb-front.png)


## Design note #23: BOM and order cost

I matched the electronic BOM to the LCSC cart and kept the PCB quote separate. This was not the exciting bit, but it matters if someone wants to know what they actually have to buy. A resistor can cost almost nothing on one board and still come in a pack of 100. My wallet noticed the difference.

**Estimated time:** 1.5 hours.

![Current-design reference for note 23](assets/costs/lcsc-checkout-2026-11-27.png)


## Design note #24: Repository and manufacturing files

I uploaded the editable KiCad/CAD sources, images, BOM and production files. The source and manufacturing exports are both in the repo. Uploading them does not tell us how long the earlier design work took.

The production ZIP and CSV files are outputs from the editable PCB source. This step is about preparing a reproducible order, not claiming the physical board is assembled.

**Estimated time:** 30 minutes.

![Current-design reference for note 24](docs/renders/pcb-top.png)


## About the times and pictures

After removing the two quick inner-layer notes, the rounded estimates above total **27 hours**. They are my best retrospective guess for the design tasks, not a record of hours actually tracked. Every image is a relevant view of the **current** design, not proof of what existed at the time of an older note. I still need real dated assembly photos, measurements and test results when the board is built.










