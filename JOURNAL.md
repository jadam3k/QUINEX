# QUINEX design journal

This is a **retrospective breakdown** of the digital design. I did not log the original work hour by hour. The rounded times below are my rough estimate of how long these parts could have taken me; they are **not tracked hours** and should not be submitted as an hourly time record. The images are focused crops of current KiCad exports or current renders, not dated screenshots from each old session. The order follows the design work, but the exact dates of those sessions are unknown.

## Devlog #01: Idea and rough plan

I wanted a six-port switch I could actually use at home. I wrote down the basic shape of the project: one board, six RJ45 ports, a 5 V input and a case that works on a desk or on DIN 35 mm. The case already made me think about where every socket would face.

**Rough time:** 1 hour (retrospective estimate).

![Idea and rough plan](docs/renders/enclosure-studio.png)

## Devlog #02: Choosing the main parts

I settled on the RTL8370N-VB-CG, RJ45 sockets with magnetics, a DC jack and two regulators for the lower rails. The part names and footprints ended up in the editable schematic and BOM. I had to keep the mechanical size in mind too, because six sockets are not exactly tiny.

**Rough time:** 2 hours (retrospective estimate).

![Choosing the main parts](assets/journal/pcb-rj45-row.svg)

## Devlog #03: Schematic: DC jack and 5 V input

I started the power drawing with DC1 and the 5 V net. This is the entry point for the whole board, so I wanted the power path to be easy to follow before adding the converters.

**Rough time:** 1 hour (retrospective estimate).

![Schematic: DC jack and 5 V input](assets/journal/dc-input.svg)

## Devlog #04: Schematic: 3.3 V buck

I drew the AP63201WU section with L5, input and output capacitors and the feedback resistors. This rail goes to the switch and its support parts. I double checked the SW, BST and FB connections because a regulator can look neat and still be wired wrong.

**Rough time:** 2 hours (retrospective estimate).

![Schematic: 3.3 V buck](assets/journal/regulator-3v3.svg)

## Devlog #05: Schematic: 1.1 V buck

Then I added the AP63301WU section for the 1.1 V rail. It needed its own inductor, capacitors and feedback network. Having two similar supplies on one sheet made the net labels extra important.

**Rough time:** 2 hours (retrospective estimate).

![Schematic: 1.1 V buck](assets/journal/regulator-1v1.svg)

## Devlog #06: Schematic: regulator review

I went back over the power sections, including the bootstrap capacitor connection and feedback paths. The current schematic is the result of that review. Little power-stage details took way more attention than their size on the page suggests.

**Rough time:** 1 hour (retrospective estimate).

![Schematic: regulator review](assets/journal/regulator-3v3.svg)

## Devlog #07: Schematic: RTL8370N power and port nets

I added the main switch symbol and its supply connections, then named the port signals. There are so many pins that I did not want to rely on following long wires across the whole sheet. My eyes deserved a break.

**Rough time:** 2 hours (retrospective estimate).

![Schematic: RTL8370N power and port nets](assets/journal/switch-controller.svg)

## Devlog #08: Schematic: 25 MHz clock

I connected X1 and the nearby clock parts to the switch. The crystal area is small, but a missing or wrong clock would stop the whole thing from starting.

**Rough time:** 1 hour (retrospective estimate).

![Schematic: 25 MHz clock](assets/journal/clock.svg)

## Devlog #09: Schematic: RJ45 connectors, first group

I added the first group of HR911130A connectors and mapped their Ethernet pairs to the matching port nets. The integrated magnetics are why these are not just generic eight-pin connectors.

**Rough time:** 2 hours (retrospective estimate).

![Schematic: RJ45 connectors, first group](assets/journal/rj45-ports-top.svg)

## Devlog #10: Schematic: remaining RJ45 ports and LEDs

I repeated the port connections for the remaining sockets and their LED signals, then checked the port names so the repeated blocks did not get mixed up. Repetition is nice until you copy one wrong label five times.

**Rough time:** 2 hours (retrospective estimate).

![Schematic: remaining RJ45 ports and LEDs](assets/journal/rj45-ports-middle.svg)

## Devlog #11: Schematic: final connection pass

I reviewed the current schematic as a whole: power, clock, switch and six ports. This is a review of the digital design, not a claim that the physical board has been tested.

**Rough time:** 1 hour (retrospective estimate).

![Schematic: final connection pass](assets/schematic/QuinexPCB.svg)

## Devlog #12: PCB: outline and mounting holes

I made the four-layer board outline and planned the mounting holes. The finished outline is about 90.75 by 65 mm. I needed room for the case fasteners and the connector bodies, not just for copper.

**Rough time:** 2 hours (retrospective estimate).

![PCB: outline and mounting holes](assets/pcb-layout.svg)

## Devlog #13: PCB: RJ45 row placement

I lined up the five front-facing RJ45 sockets and placed the other socket to fit the enclosure idea. The row had to be straight and reachable once the lid was on. Here is that part of the current KiCad layout.

**Rough time:** 2 hours (retrospective estimate).

![PCB: RJ45 row placement](assets/journal/pcb-rj45-row.svg)

## Devlog #14: PCB: switch and clock placement

I placed U1 and X1 on the board and kept the clock section close to the switch. This was the point where the huge schematic started looking like an actual board.

**Rough time:** 2 hours (retrospective estimate).

![PCB: switch and clock placement](assets/journal/pcb-switch-area.svg)

## Devlog #15: PCB: regulators and DC input placement

I placed the two buck sections and DC jack around the rest of the board. The input, inductors and capacitors had to fit without getting in the way of the RJ45 footprints or the case opening.

**Rough time:** 2 hours (retrospective estimate).

![PCB: regulators and DC input placement](assets/journal/pcb-power-area.svg)

## Devlog #16: PCB: small parts and 3D footprint check

I placed the passives and looked over the footprints in the 3D view. Some imported 3D models needed alignment so the rendered component bodies matched the PCB surface. A 3D model floating around is a bad way to measure a case.

**Rough time:** 2 hours (retrospective estimate).

![PCB: small parts and 3D footprint check](docs/renders/pcb-top.png)

## Devlog #17: Routing: F.Cu

I routed the top copper around the placed parts. This layer carries a lot of the visible connections from the switch to its nearby components. The image is the current top-layer KiCad export.

**Rough time:** 3 hours (retrospective estimate).

![Routing: F.Cu](assets/routing-f-cu.svg)

## Devlog #18: Routing: In1.Cu

I continued the four-layer routing on the first inner copper layer. I checked how the vias and the layer changes connected back to the top side.

**Rough time:** 2 hours (retrospective estimate).

![Routing: In1.Cu](assets/routing-in1-cu.svg)

## Devlog #19: Routing: In2.Cu

I worked through the second inner copper layer separately. Having two inner layers helped me keep the board compact, but it also meant checking what each layer was really doing instead of just staring at the top.

**Rough time:** 2 hours (retrospective estimate).

![Routing: In2.Cu](assets/routing-in2-cu.svg)

## Devlog #20: Routing: B.Cu

I finished the bottom copper connections and checked them with the rest of the stackup. The rear view also helped me see the through-hole connector pins and mounting area.

**Rough time:** 3 hours (retrospective estimate).

![Routing: B.Cu](assets/routing-b-cu.svg)

## Devlog #21: PCB: review and exports

I reviewed the layout and generated the current PCB images and production output. The repo includes the editable KiCad project plus a production ZIP, BOM and placement-related files. These are digital design outputs, not proof of a built board.

**Rough time:** 2 hours (retrospective estimate).

![PCB: review and exports](docs/renders/pcb-rear.png)

## Devlog #22: CAD: desk enclosure

I designed the printable case around the board and its connectors. The PCB needs to sit on actual supports, with openings for the RJ45 row and the DC jack. The case can stand on a desk with rubber feet.

**Rough time:** 3 hours (retrospective estimate).

![CAD: desk enclosure](assets/case-assembly.png)

## Devlog #23: CAD: removable DIN mount

I added the DIN 35 mm mounting option as a removable part. I wanted the same switch to work on a desk without a giant rail clip hanging off it. The assembled CAD view shows the current case idea.

**Rough time:** 2 hours (retrospective estimate).

![CAD: removable DIN mount](docs/renders/enclosure-studio.png)

## Devlog #24: CAD and PCB presentation

I exported the assembly STEP, kept the editable Fusion design and made PCB/case renders for the README. I checked that the images show the current connector positions rather than an older 3D view.

**Rough time:** 2 hours (retrospective estimate).

![CAD and PCB presentation](docs/renders/pcb-front.png)

## Devlog #25: BOM and order cost

I matched the electronic parts to the BOM and the LCSC cart, then kept the PCB quote separate. The README shows the quoted order totals and what is not included yet, like printing and fasteners.

**Rough time:** 2 hours (retrospective estimate).

![BOM and order cost](assets/costs/lcsc-checkout-2026-11-27.png)

## Devlog #26: Repository and manufacturing files

I uploaded the editable KiCad/CAD sources, images, BOM and production files. Git records the import and later production-file commit on 29 November 2026. Those timestamps show publication, not every earlier design hour.

**Rough time:** 1 hour (retrospective estimate).

![Repository and manufacturing files](docs/renders/pcb-top.png)

## Time and next step

The rounded estimates above add up to **about 49 hours** of digital design and documentation. **Tracked historical hours: unavailable.** The Git history begins with a completed project import, so it cannot prove the time spent on earlier stages.

I still need to add real assembly photos, bench measurements and test results after building the board. For any new work I can record the actual start/end time and attach a screenshot or photo made in that session. That is how the next entries can really be hourly.

