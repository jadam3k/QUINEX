# QUINEX design journal

These notes reconstruct the design stages from the project files. I did not log the original sessions hour by hour. The rounded durations below are rough retrospective estimates, not tracked time. The entries below describe what appears in the finished design; they are not timestamped progress reports. Each note includes a relevant image of the current design. The images are references, not screenshots captured during the older session.

## Design note #01: Idea and rough plan

I wanted a six-port switch I could actually use at home. The basic shape of the project is: one board, six RJ45 ports, a 5 V input and a case that works on a desk or on DIN 35 mm. The case already made me think about where every socket would face.

The image below is only a look at the finished digital assembly. It shows where the idea ended up, not what was on my screen on day one.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 01](docs/renders/enclosure-studio.png)


## Design note #02: Choosing the main parts

I settled on the RTL8370N-VB-CG, RJ45 sockets with magnetics, a DC jack and two regulators for the lower rails. The part names and footprints ended up in the editable schematic and BOM. I had to keep the mechanical size in mind too, because six sockets are not exactly tiny.

The important thing here was matching the electrical job of each part to its footprint and physical size. The switch and the sockets set most of the board's shape before routing even started.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 02](assets/journal/switch-controller.svg)


## Design note #03: Schematic: DC jack and 5 V input

I started the power drawing with DC1 and the 5 V net. This is the entry point for the whole board, so I wanted the power path to be easy to follow before adding the converters.

The jack itself is a simple part. The useful check was following its 5 V and ground connections into the rest of the supply, not spending a whole hour drawing a jack symbol.

**Rough effort:** about 30 minutes (retrospective estimate, not tracked).

![Current-design reference for note 03](assets/journal/dc-input.svg)


## Design note #04: Schematic: 3.3 V buck

I drew the AP63201WU section with L5, input and output capacitors and the feedback resistors. This rail goes to the switch and its support parts. I double checked the SW, BST and FB connections because a regulator can look neat and still be wired wrong.

The feedback divider and the SW/BST side need more care than the input label. A small wiring mistake here would affect the whole 3.3 V rail, so this was one of the denser schematic blocks.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 04](assets/journal/regulator-3v3.svg)


## Design note #05: Schematic: 1.1 V buck

Then I added the AP63301WU section for the 1.1 V rail. It needed its own inductor, capacitors and feedback network. Having two similar supplies on one sheet made the net labels extra important.

I kept this regulator separate from the 3.3 V section so the two inductors and resistor values would not get mixed up. Similar-looking power blocks are where copy mistakes hide.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 05](assets/journal/regulator-1v1.svg)


## Design note #06: Schematic: regulator review

I went back over the power sections, including the bootstrap capacitor connection and feedback paths. The current schematic is the result of that review. Little power-stage details took way more attention than their size on the page suggests.

The current schematic shows the corrected regulator connections. This note is about reviewing those nodes, not a claim that I measured a working supply on a real board.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 06](assets/journal/regulator-3v3.svg)


## Design note #07: Schematic: RTL8370N power and port nets

I added the main switch symbol and its supply connections, then named the port signals. There are so many pins that I did not want to rely on following long wires across the whole sheet. My eyes deserved a break.

Power pins, MDI pairs and LED pins all meet in this one device. The tricky bit was keeping a consistent naming pattern across six ports so the schematic stayed readable.

**Rough effort:** about 3 hours (retrospective estimate, not tracked).

![Current-design reference for note 07](assets/journal/switch-controller.svg)


## Design note #08: Schematic: 25 MHz clock

I connected X1 and the nearby clock parts to the switch. The crystal area is small, but a missing or wrong clock would stop the whole thing from starting.

The clock area was shorter to draw than the Ethernet sections. It still needed a close look because the switch depends on this signal to start.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 08](assets/journal/clock.svg)


## Design note #09: Schematic: RJ45 connectors, first group

I added the first group of HR911130A connectors and mapped their Ethernet pairs to the matching port nets. The integrated magnetics are why these are not just generic eight-pin connectors.

This group introduced the pattern for the repeated sockets. I followed the pair names from the switch to the magnetics instead of treating every RJ45 symbol as interchangeable.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 09](assets/journal/rj45-ports-top.svg)


## Design note #10: Schematic: remaining RJ45 ports and LEDs

I repeated the port connections for the remaining sockets and their LED signals, then checked the port names so the repeated blocks did not get mixed up. Repetition is nice until you copy one wrong label five times.

The later connector blocks were repetitive, which made them quicker to draw but easier to mislabel. I checked the port number and LED names as a pair.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 10](assets/journal/rj45-ports-middle.svg)


## Design note #11: Schematic: final connection pass

I reviewed the current schematic as a whole: power, clock, switch and six ports. This is a review of the digital design, not a claim that the physical board has been tested.

This is a whole-sheet reference for the final schematic review. It does not show how the page looked during the original session.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 11](assets/schematic/QuinexPCB.svg)


## Design note #12: PCB: outline and mounting holes

I made the four-layer board outline and planned the mounting holes. The finished outline is about 90.75 by 65 mm. I needed room for the case fasteners and the connector bodies, not just for copper.

The board boundary and holes are mechanical constraints as well as an electrical canvas. If these move late, the enclosure and connector openings also have to move.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 12](assets/pcb-layout.svg)


## Design note #13: PCB: RJ45 row placement

I lined up the five front-facing RJ45 sockets and placed the other socket to fit the enclosure idea. The row had to be straight and reachable once the lid was on. Here is that part of the current KiCad layout.

The front RJ45 row sets the edge of the enclosure. Spacing those large through-hole parts was a mechanical placement task before it became a routing task.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 13](assets/pcb-layout.svg)


## Design note #14: PCB: switch and clock placement

I placed U1 and X1 on the board and kept the clock section close to the switch. This was the point where the huge schematic started looking like an actual board.

U1 and X1 are shown in the current layout. Keeping the clock parts near the switch made more sense than placing them wherever a gap appeared.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 14](assets/pcb-layout.svg)


## Design note #15: PCB: regulators and DC input placement

I placed the two buck sections and DC jack around the rest of the board. The input, inductors and capacitors had to fit without getting in the way of the RJ45 footprints or the case opening.

The regulators and jack had to fit around the large connector footprints. This is placement only; the routing work has its own entries below.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 15](assets/pcb-layout.svg)


## Design note #16: PCB: small parts and 3D footprint check

I placed the passives and looked over the footprints in the 3D view. Some imported 3D models needed alignment so the rendered component bodies matched the PCB surface. A 3D model floating around is a bad way to measure a case.

The 3D view helped catch imported model offsets. That is different from moving the electrical footprint, because a nice render must still agree with the actual pads.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 16](docs/renders/pcb-top.png)


## Design note #17: Routing: F.Cu

I routed the top copper around the placed parts. This layer carries a lot of the visible connections from the switch to its nearby components. The image is the current top-layer KiCad export.

Top copper was the first routing view I could inspect directly. The dense area around the switch takes more work than a straight power line, no surprise there.

**Rough effort:** about 3 hours (retrospective estimate, not tracked).

![Current-design reference for note 17](assets/routing-f-cu.svg)


## Design note #18: Routing: In1.Cu

I continued the four-layer routing on the first inner copper layer. I checked how the vias and the layer changes connected back to the top side.

Inner layer one is shown separately so the stackup does not become one unreadable pile of lines. Vias and layer changes were part of the review.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 18](assets/routing-in1-cu.svg)


## Design note #19: Routing: In2.Cu

I worked through the second inner copper layer separately. Having two inner layers helped me keep the board compact, but it also meant checking what each layer was really doing instead of just staring at the top.

Inner layer two had its own job in the four-layer board. Keeping the exports separate makes it possible to spot a mistake on one layer without hiding it under another.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 19](assets/routing-in2-cu.svg)


## Design note #20: Routing: B.Cu

I finished the bottom copper connections and checked them with the rest of the stackup. The rear view also helped me see the through-hole connector pins and mounting area.

The bottom export shows the other side of the through-hole sockets and the remaining tracks. It is also a good reminder that the back of the PCB is real, not free space.

**Rough effort:** about 3 hours (retrospective estimate, not tracked).

![Current-design reference for note 20](assets/routing-b-cu.svg)


## Design note #21: PCB: review and exports

I reviewed the layout and generated the current PCB images and production output. The repo includes the editable KiCad project plus a production ZIP, BOM and placement-related files. These are digital design outputs, not proof of a built board.

The PCB export and render show the current revision. Manufacturing files should always be regenerated if the board source changes later.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 21](docs/renders/pcb-rear.png)


## Design note #22: CAD: desk enclosure

I designed the printable case around the board and its connectors. The PCB needs to sit on actual supports, with openings for the RJ45 row and the DC jack. The case can stand on a desk with rubber feet.

The desk case needs supports for the PCB and openings that still let fingers and cables reach the connectors. A box with six sockets trapped inside would be a pretty bad switch.

**Rough effort:** about 3 hours (retrospective estimate, not tracked).

![Current-design reference for note 22](assets/case-assembly.png)


## Design note #23: CAD: removable DIN mount

I added the DIN 35 mm mounting option as a removable part. I wanted the same switch to work on a desk without a giant rail clip hanging off it. The assembled CAD view shows the current case idea.

The removable rail mount is a separate mechanical option. That lets the same enclosure work on a desk without needing a rail just to keep it upright.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 23](docs/renders/enclosure-studio.png)


## Design note #24: CAD and PCB presentation

I exported the assembly STEP, kept the editable Fusion design and made PCB/case renders for the README. I checked that the images show the current connector positions rather than an older 3D view.

These renders are presentation material made from the current CAD and PCB. They are useful for explaining the project, but they are not build photos.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 24](docs/renders/pcb-front.png)


## Design note #25: BOM and order cost

I matched the electronic parts to the BOM and the LCSC cart, then kept the PCB quote separate. The README shows the quoted order totals and what is not included yet, like printing and fasteners.

The cart image records a quoted purchase total, not a price that stays valid forever. The BOM also distinguishes what is fitted on one board from minimum purchase quantities.

**Rough effort:** about 2 hours (retrospective estimate, not tracked).

![Current-design reference for note 25](assets/costs/lcsc-checkout-2026-11-27.png)


## Design note #26: Repository and manufacturing files

I uploaded the editable KiCad/CAD sources, images, BOM and production files. The source and manufacturing exports are both in the repo. Uploading them does not tell us how long the earlier design work took.

The production ZIP and CSV files are outputs from the editable PCB source. This step is about preparing a reproducible order, not claiming the physical board is assembled.

**Rough effort:** about 1 hour (retrospective estimate, not tracked).

![Current-design reference for note 26](docs/renders/pcb-top.png)


## About the times and pictures

The rounded estimates above total **about 44.5 hours**. They are my best retrospective guess for the design tasks, not a record of hours actually tracked. Every image is a relevant view of the **current** design, not proof of what existed at the time of an older note. I still need real dated assembly photos, measurements and test results when the board is built.

