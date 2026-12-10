
# QUINEX

![QUINEX desk enclosure](docs/renders/enclosure-studio.png)

QUINEX is a 6-port Ethernet switch that I designed because I wanted to learn more about networking and PCB design. Some of my friends study IT and networking and they talked to me about it. I also need another Ethernet switch at home, so I decided to try making one myself.

## How it works

The switch uses a Realtek RTL8370N-VB-CG chip to connect devices on the same local network. It has six RJ45 ports and uses a regulated 5V power supply. The PCB has four copper layers and is 90.75 x 65 mm.

There is no separate microcontroller or firmware to upload. The switch chip uses its hardware configuration to start. (im lazy)

## PCB

![Current PCB front view](docs/renders/pcb-front.png)

| Top view | Rear view |
|---|---|
| ![PCB from above](docs/renders/pcb-top.png) | ![PCB from the rear](docs/renders/pcb-rear.png) |

### PCB layout

![PCB component layout](assets/pcb-layout.svg)

### Routing

#### F.Cu (top)

![Top copper routing](assets/routing-f-cu.svg)

#### In1.Cu

![Inner layer 1 copper](assets/routing-in1-cu.svg)

#### In2.Cu

![Inner layer 2 copper](assets/routing-in2-cu.svg)

#### B.Cu (bottom)

![Bottom copper routing](assets/routing-b-cu.svg)

### Schematic

![QUINEX schematic](assets/schematic/QuinexPCB.svg)

[Open the full schematic](assets/schematic/QuinexPCB.svg)

## Case

I designed a small 3D printed case for the PCB. It can sit on a desk with rubber feet or be mounted on a 35 mm DIN rail. The DIN mount is removable.

[Original enclosure CAD view](assets/case-assembly.png)

## Project files

- [KiCad project](QuinexPCB/QuinexPCB.kicad_pro)
- [KiCad schematic](QuinexPCB/QuinexPCB.kicad_sch)
- [KiCad PCB](QuinexPCB/QuinexPCB.kicad_pcb)
- [STEP file of the full assembly](assets/quinex-assembly.step)
- [Fusion case design](assets/quinex-case.f3d)
- [Blender scene](cad/quinex-render-studio.blend)
- [BOM (CSV)](BOM.csv)

## How to build it :p

1. Open the KiCad files and check the PCB and its four-layer stackup before ordering it.
2. Solder the SMD parts, RJ45 connectors and DC jack. Check component orientation and make sure there are no shorts.
3. Print the bottom case and top cover. Put the PCB inside and close the case using four M3x12 screws. Add the rubber feet.
4. If you want to use a DIN rail, attach the DIN mount with two low-head M3x8 screws. Attach the clamp with two M3x6 screws and square nuts. Check that it fits the rail.
5. Check the DC jack polarity and use a regulated 5V supply with a current limit. Check the 3.3V and 1.1V rails first, then test the connection and data transfer on all six ports.
## BOM

[Full PCB BOM CSV](BOM.csv) · [LCSC cart export](assets/costs/lcsc-cart-2026-11-27.csv)

Quantities and prices below are from my LCSC cart export on 2026-11-27. Line costs are the rounded amounts shown in that export.

| Part | MPN | Link | Qty | Buy qty | Unit ($) | Cost ($) |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 100 nF ceramic capacitor, 0603, 50 V, X7R, +/-10% | AC0603KRX7R9BB104 | [LCSC](https://www.lcsc.com/product-detail/C149620.html) | 8 | 50 | 0.0122 | 0.61 |
| 10 nF ceramic capacitor, 0402 | CL05B103KB5NNNC | [LCSC](https://www.lcsc.com/product-detail/C15195.html) | 24 | 100 | 0.0033 | 0.33 |
| 1 uF ceramic capacitor, 0603, 25 V, X5R | CL10A105KA8NNNC | [LCSC](https://www.lcsc.com/product-detail/C5673.html) | 3 | 50 | 0.0293 | 1.47 |
| 1 nF ceramic capacitor, 0402 | 0402B102K500NT | [LCSC](https://www.lcsc.com/product-detail/C1523.html) | 2 | 100 | 0.0017 | 0.17 |
| 10 uF ceramic capacitor, 0805 | CL21A106KAYNNNE | [LCSC](https://www.lcsc.com/product-detail/C15850.html) | 4 | 20 | 0.0309 | 0.62 |
| 15 pF ceramic capacitor, 0603, 50 V, C0G | CL10C150JB8NNNC | [LCSC](https://www.lcsc.com/product-detail/C1644.html) | 2 | 50 | 0.0112 | 0.56 |
| 22 uF ceramic capacitor, 1206 | CL31A226KAHNNNE | [LCSC](https://www.lcsc.com/product-detail/C12891.html) | 5 | 20 | 0.0775 | 1.55 |
| 100 pF ceramic capacitor, 0603 | C0603C101F5GACTU | [LCSC](https://www.lcsc.com/product-detail/C2167591.html) | 1 | 5 | 0.1684 | 0.84 |
| 1 nF ceramic capacitor, 1206 | 1206B102K202NT | [LCSC](https://www.lcsc.com/product-detail/C9196.html) | 1 | 30 | 0.0159 | 0.48 |
| Semtech switching diode, SOD-123 | 1N4148W | [LCSC](https://www.lcsc.com/product-detail/C81598.html) | 1 | 50 | 0.0116 | 0.58 |
| XKB through-hole DC barrel jack | DC-005-5A-2.0 | [LCSC](https://www.lcsc.com/product-detail/C381116.html) | 1 | 5 | 0.2290 | 1.15 |
| HanRun shielded through-hole RJ45 jack with magnetics | HR911130A | [LCSC](https://www.lcsc.com/product-detail/C54408.html) | 6 | 6 | 2.4857 | 14.91 |
| 1 µH power inductor, 1008 | IHHP1008AZER1R0M01 | [LCSC](https://www.lcsc.com/product-detail/C2041556.html) | 2 | 5 | 0.2051 | 1.03 |
| 2.2 uH shielded power inductor, 5.4 x 5.2 x 3.0 mm, +/-20% | FXL0530-2R2-M | [LCSC](https://www.lcsc.com/product-detail/C177247.html) | 1 | 5 | 0.2667 | 1.33 |
| 6.8 uH shielded power inductor, 5.4 x 5.2 mm | FXL0530-6R8-M | [LCSC](https://www.lcsc.com/product-detail/C177249.html) | 1 | 5 | 0.2469 | 1.23 |
| 2.49 kΩ resistor, 0603, 0.1 W, ±1% | RC0603FR-072K49L | [LCSC](https://www.lcsc.com/product-detail/C108190.html) | 1 | 100 | 0.0026 | 0.26 |
| 30 kΩ resistor, 0603 | 0603WAF3002T5E | [LCSC](https://www.lcsc.com/product-detail/C22984.html) | 1 | 100 | 0.0017 | 0.17 |
| 80.6 kΩ resistor, 0603 | 0603WAF8062T5E | [LCSC](https://www.lcsc.com/product-detail/C23249.html) | 1 | 100 | 0.0016 | 0.16 |
| 100 kΩ resistor, 0603 | 0603WAF1003T5E | [LCSC](https://www.lcsc.com/product-detail/C25803.html) | 1 | 100 | 0.0026 | 0.26 |
| 4.7 kΩ resistor, 0603 | 0603WAF4701T5E | [LCSC](https://www.lcsc.com/product-detail/C23162.html) | 17 | 100 | 0.0018 | 0.18 |
| 470 Ω resistor, 0603, 0.1 W, ±1% | 0603WAF4700T5E | [LCSC](https://www.lcsc.com/product-detail/C23179.html) | 12 | 100 | 0.0019 | 0.19 |
| 196 kOhm feedback resistor, 0603 | 0603WAF1963T5E | [LCSC](https://www.lcsc.com/product-detail/C22930.html) | 1 | 100 | 0.0027 | 0.27 |
| 62 kOhm feedback resistor, 0603 | 0603WAF6202T5E | [LCSC](https://www.lcsc.com/product-detail/C23221.html) | 1 | 100 | 0.0028 | 0.28 |
| Realtek Ethernet switch controller, exposed-pad LQFP-128 | RTL8370N-VB-CG | [LCSC](https://www.lcsc.com/product-detail/C2803243.html) | 1 | 1 | 5.3647 | 5.36 |
| Adjustable buck regulator, AP63201WU-7, TSOT-23-6 | AP63201WU-7 | [LCSC](https://www.lcsc.com/product-detail/C2071044.html) | 1 | 1 | 1.0420 | 1.04 |
| Diodes Incorporated adjustable buck regulator, TSOT-23-6 | AP63301WU-7 | [LCSC](https://www.lcsc.com/product-detail/C2158003.html) | 1 | 1 | 0.9594 | 0.96 |
| YXC 25 MHz, 12 pF, 4-pad crystal | X322525MOB4SI | [LCSC](https://www.lcsc.com/product-detail/C9006.html) | 1 | 5 | 0.0865 | 0.43 |

Component line totals: **$36.42**. My LCSC checkout total with shipping and discount: **$49.25**.

## What I learned

I started this project because my friends talked to me about networking and I also needed another switch at home. I thought it would be interesting to make my own instead of just buying one.

During this project I learned a lot about Ethernet switches, PCB routing and designing a case for my own electronics. Some parts were harder than I expected, but I'm happy with how the project turned out. I hope I can use it at home after building and testing it.

## AI usage

I did the PCB layout and routing myself. I used AI to help with English wording and structure in the README and journal, and to troubleshoot parts of the schematic. Writing longer technical texts in English is still hard for me.

## Thanks

I'm really happy that I had a chance to work on this project. I learned many new things and had fun making it.



## Costs

These are the amounts shown in my carts for one PCB and one set of electronic parts:

| Order | Merchandise | Shipping | Discount / duties | Total |
| --- | ---: | ---: | ---: | ---: |
| JLCPCB, one four-layer PCB | $8.00 | $6.29 | $8.85 duties and taxes | **$23.14** |
| LCSC, 27 component lines | $36.51 | $12.83 | −$0.09 discount | **$49.25** |
| **PCB + components currently quoted** | | | | **$72.39** |

The LCSC CSV's individually rounded line totals add to $36.42. Checkout shows $36.51 before its $0.09 discount, so both sources reconcile to the same $49.25 payable amount. Case printing, screws, feet, power supply, cables, and any later price or shipping changes are not included in this subtotal and need prices before a full Forge funding request.

![My JLCPCB PCB quote](assets/jlcpcb-pcb-quote.png)

![My LCSC checkout](assets/costs/lcsc-checkout-2026-11-27.png)
