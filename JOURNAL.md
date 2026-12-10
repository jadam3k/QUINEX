# QUINEX build journal

> Retrospective notes made from the current KiCad, CAD and repo files. I didn't keep hourly entries while designing it. The time ranges below are retrospective guesses about the effort, not tracked hours or proof of time worked. The images show the current design, not snapshots taken at each step. This journal covers the design stage; it doesn't claim that the board has been assembled or tested.

## Idea and planning — estimated time: 1–2 hours

I wanted a six port switch that I could use at home. The plan was a proper PCB plus a case that works on a desk and on a DIN rail. I picked the RTL8370N-VB-CG for the switch and planned around its power and Ethernet connections.

![Current assembled design](docs/renders/enclosure-studio.png)

Next was the schematic. There were quite a lot of connections waiting for me.

## Schematic: input power — estimated time: 2–3 hours

I started with the 5 V input and the DC jack. This rail feeds the two regulators and the rest of the board. I kept the power entry and protection/decoupling parts together so it was easier to check where power goes.

![Current full schematic](assets/schematic/QuinexPCB.svg)

Next I needed the lower voltage rails for the switch chip.

## Schematic: 3.3 V and 1.1 V rails — estimated time: 4–6 hours

I added the AP63201WU and AP63301WU regulator sections with their inductors, capacitors and feedback parts. I checked the names of the 3.3 V and 1.1 V nets against the switch pins. Power sections were the part where I had to slow down and actually follow every connection.

![Current PCB with the power components](docs/renders/pcb-top.png)

Next was the main switch chip and its clock.

## Schematic: switch controller and clock — estimated time: 4–6 hours

I connected the RTL8370N-VB-CG and the 25 MHz crystal. The chip has a lot of pins, so I used clear net names for the ports, LEDs and power rails. That made the drawing a bit less scary to read.

![Current schematic](assets/schematic/QuinexPCB.svg)

Next I connected the six Ethernet ports.

## Schematic: RJ45 ports and LEDs — estimated time: 5–7 hours

I added six HR911130A RJ45 connectors with magnetics and connected the port signals and LED lines. I checked the repeated port names so the connectors did not end up mixed together. The schematic now shows the full path from the switch to the jacks.

![Current schematic showing the complete design](assets/schematic/QuinexPCB.svg)

Next was moving it all onto the board.

## PCB layout: outline and placement — estimated time: 4–6 hours

I made the four layer PCB, placed the switch, the six RJ45 connectors, power input and support parts, then fitted the outline and mounting holes around them. The finished board measures 90.75 × 65 mm. I also looked at the 3D view because a footprint can look fine in 2D and still look pretty weird as a physical part.

![Current PCB layout](assets/pcb-layout.svg)

Next was routing. Lots of it.

## PCB routing: top layer — estimated time: 4–6 hours

I routed the top copper around the placed parts, keeping the component connections readable. This is the current top layer export.

![Current F.Cu routing](assets/routing-f-cu.svg)

Next were the inner layers.

## PCB routing: inner layers — estimated time: 5–7 hours

I used both inner copper layers in the four layer stackup. I checked the power and signal connections through the vias and kept the layer names in the exports so someone else can inspect them too.

![Current In1.Cu routing](assets/routing-in1-cu.svg)

![Current In2.Cu routing](assets/routing-in2-cu.svg)

Next I finished the bottom side.

## PCB routing: bottom layer and review — estimated time: 5–7 hours

I finished the remaining routes on B.Cu and reviewed the whole layout in KiCad. I also checked the component 3D models and their positions so the board render matches the physical assembly better.

![Current B.Cu routing](assets/routing-b-cu.svg)

![Current rear view](docs/renders/pcb-rear.png)

Next was the enclosure and the files someone would need to build it.

## Enclosure and exports — estimated time: 6–10 hours

I designed a 3D printable case for desktop use with a removable DIN 35 mm mount. I exported the CAD assembly and PCB production files and put the editable KiCad and CAD sources in the repo. The case is designed around the connector positions on the board.

![Current enclosure assembly](assets/case-assembly.png)

Next is ordering, assembly and testing. I will add real build photos and results when I do that.

## Time summary

- Planning and schematic: **estimated 16–24 hours**
- PCB placement and four layer routing: **estimated 18–26 hours**
- Enclosure and exports: **estimated 6–10 hours**
- **Total estimated effort: 40–60 hours. Tracked hours: not verifiable from the available files.**

The Git history starts with a project import on 29 November 2026. It doesn't record the earlier design sessions or how long they took. These estimates should not be submitted as tracked hours. If I find my dated notes or screenshots I can add the real sessions.



