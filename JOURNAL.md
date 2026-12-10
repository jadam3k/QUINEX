# QUINEX design journal

These are retrospective notes from the editable KiCad and CAD files. The screenshots are cropped from the current KiCad schematic export or current PCB exports, so each one shows the part I'm talking about. They are **not** dated screenshots of earlier work sessions. I didn't record each hour when I did this work, and I can't recover those hours from the two Git import commits. The time for these older steps is therefore **not recorded**.

## 1. The idea and the board plan

I wanted a six port switch for home use, with a case that could sit on my desk or clip onto a DIN 35 mm rail. I planned one four layer board with the switch chip, power stages, six RJ45 sockets and a DC input. I had to make the connector row and the case fit together, which sounded easier before I looked at six actual RJ45 models.

**Time:** not recorded.

![Current PCB component placement](assets/pcb-layout.svg)

## 2. Schematic: 5 V input

I added the DC jack and the 5 V input parts first. This is where the power comes into the board, before the lower voltage rails. The cropped KiCad view shows the connector and its nearby connections, instead of the whole massive sheet.

**Time:** not recorded.

![KiCad schematic crop of DC input](assets/journal/dc-input.svg)

## 3. Schematic: 3.3 V regulator

I added the AP63201WU section for the 3.3 V rail, with its inductor, capacitors and feedback network. I wanted the power path and the feedback path to be easy to follow because that is the bit I kept checking twice.

**Time:** not recorded.

![KiCad schematic crop of 3.3 V regulator](assets/journal/regulator-3v3.svg)

## 4. Schematic: 1.1 V regulator

The switch also needs the 1.1 V rail. I added the AP63301WU section and its surrounding passives. Two switching supplies on one board meant I had to keep the net names and the two feedback networks straight. My brain was not a fan of doing this at midnight.

**Time:** not recorded.

![KiCad schematic crop of 1.1 V regulator](assets/journal/regulator-1v1.svg)

## 5. Schematic: switch controller

Then I connected the RTL8370N-VB-CG. It has a lot of pins, so I named the Ethernet port signals, LED lines and supply nets. The cropped schematic is the controller area. I still needed to check each repeated port against its connector.

**Time:** not recorded.

![KiCad schematic crop of switch controller](assets/journal/switch-controller.svg)

## 6. Schematic: crystal

I added the 25 MHz crystal and its nearby parts for the switch clock. This is a small part of the sheet, but the clock connection matters quite a lot more than its size suggests.

**Time:** not recorded.

![KiCad schematic crop of crystal circuit](assets/journal/clock.svg)

## 7. Schematic: six RJ45 ports

I connected the six HR911130A sockets with magnetics to the switch port nets and LED lines. The two crops show the upper and middle connector groups; the remaining sockets use the same style of connection. Keeping the repeated signals from crossing into the wrong port took some attention.

**Time:** not recorded.

![KiCad schematic crop of upper RJ45 ports](assets/journal/rj45-ports-top.svg)

![KiCad schematic crop of middle RJ45 ports](assets/journal/rj45-ports-middle.svg)

## 8. PCB placement and four layer routing

I placed the switch, six sockets, regulators and input parts on the 90.75 × 65 mm board. Then I routed the four copper layers. The images below are the current KiCad exports of each layer, not old in-progress screenshots.

**Time:** not recorded.

![Current F.Cu routing](assets/routing-f-cu.svg)

![Current In1.Cu routing](assets/routing-in1-cu.svg)

![Current In2.Cu routing](assets/routing-in2-cu.svg)

![Current B.Cu routing](assets/routing-b-cu.svg)

## 9. 3D models and enclosure

I checked the board in 3D and prepared the 3D printable case with its desk and removable DIN rail mounting options. The case needs the sockets and power jack to remain accessible. The image below is the current assembly render.

**Time:** not recorded.

![Current enclosure and PCB assembly](docs/renders/enclosure-studio.png)

## 10. Repository and production files

I put the editable KiCad project, BOM, CAD source, STEP export and PCB production files in the repo. Git records the first import on 29 November 2026 and the production files shortly after. That is a publication event, not evidence that the whole design took a couple of minutes.

**Time:** the Git commit timestamps are recorded; time spent preparing the files is not.

![Current PCB render](docs/renders/pcb-top.png)

## What happens next

The files show a completed digital design. I still need physical build photos, assembly notes and actual test results once I have the board. From now on I can make a new entry after each real work session, record the start/end time and attach a screenshot or photo made during that session. I won't submit these retrospective sections as hourly tracked time.

