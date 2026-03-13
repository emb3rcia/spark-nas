# spark-nas

# ⚠️ Work in progress – first hardware revision currently being designed
# Design status: Power Distribution Network done
# Next step: RAM routing

# Navigation
- [About project](#about-project)
  - [Specification](#specification)
  - [Motivation for the project](#motivation-for-the-project)
  - [Learning outcomes](#learning-outcomes)
  - [Block diagram](#block-diagram)
    - [Power diagram](#power-diagram)
    - [System diagram](#system-diagram)
  - [Design decisions](#design-decisions)
    - [Impedance values](#impedance-values)
    - [Layer stackup](#layer-stackup)
    - [Why ARM instead of x86](#why-arm-instead-of-x86)
    - [Why SATA instead of NVMe](#why-sata-instead-of-nvme)
    - [Why only 4GB of RAM](#why-only-4gb-of-ram)
    - [Why USB-C PD instead of barrel jack](#why-usb-c-pd-instead-of-barrel-jack)
    - [Why 8 layers](#why-8-layers)
    - [Why non-NDA components only](#why-non-nda-components-only)
  - [Directory overview](#directory-overview)
  - [Parts used](#parts-used)
  - [Development tools](#development-tools)
  - [Features](#features)
- [Documentation](#documentation)
- [Blog post](#blog-post)
- [Project status](#project-status)
- [Images](#images)
- [License](#license)
- [Bill of Materials](#bom)

# About project

spark-nas is non-NDA fully open source 8-layer USB-C powered NAS supporting 3 SATA III 2.5-inch drives based on a custom PCB using a 4-core ARM-based CPU (Rockchip RK3568). It provides the user with a GbE Ethernet port for connectivity, 16GB of eMMC 5.1 storage and 4GB of LPDDR4x RAM.

Even though it is fully a hobby project, it is designed for replicability by anyone and is fully documented. 

## Specification

- SoC: Rockchip RK3568
- RAM: 4GB LPDDR4x 16 bit bus
- Storage: 16GB eMMC 5.1 and SD Card for bring-up
- Connectivity: 2x USB 2.0 Type A port and 1x HDMI port for initial configuration
- Drive Connectivity: 3x SATA III 7-pin data connector and 3x MOLEX KK 254 connector providing 5V
- Networking: 1x RJ45 Gigabit Ethernet port

## Motivation for the project

spark-nas originated from my need for a NAS that doesn't need to be very fast but needs to be inexpensive to expand. I am fine with SATA III speeds, and as such, I decided to make a cost-effective NAS based on RK3568. I love tinkering, which is why I decided to design my own PCB for this project. It is also a good learning project.

## Learning outcomes

Learning outcomes will be shared after finishing project

## Block diagram

### Power diagram

![Power diagram](Images/Power.svg)

### System diagram

![System diagram](Images/System.svg)

## Design decisions

- Multiple controlled impedances for various types of traces
- Three solid GND planes to provide continuous return paths for high-speed interfaces and reduce EMI
- Dedicated split power plane
- Cascade power-on sequence
- Cascaded power delivery (20V input, bucks powered using 5V for lowered voltage drop)
- FR4, 1.6mm thickness
- Via-In-Pad using JLCPCB's free Plated-Over Filled Via technology

### Impedance values

- 100 Ohm differential controlled impedance for SATA 3.0 and HDMI traces and for Ethernet differential pairs between PHY and port with integrated magnetics.
- 90 Ohm differential controlled impedance for USB 2.0 High-Speed traces
- 80 Ohm differential / 40 Ohm single-ended controlled impedance for LPDDR4x (Target impedance values will be derived from the final PCB stackup and vendor impedance calculator)
- 50 Ohm single-ended controlled impedance for general-purpose single-ended traces requiring controlled impedance.

### Layer stackup

8-layer stackup (JLC08081H-1080) with individual layers divided into roles:
- F.Cu / Layer 1: Signal (High-speed), decoupling and power
- In.1 / Layer 2: Solid GND plane
- In.2 / Layer 3: Signal (High-speed)
- In.3 / Layer 4: Power (Split plane)
- In.4 / Layer 5: Power (Split plane)
- In.5 / Layer 6: Signal (High-speed and low-speed)
- In.6 / Layer 7: Solid GND plane
- B.Cu / Layer 8: Signal (Low-speed) and decoupling

### Why ARM instead of x86

At the current state of the market, there are almost no open-source x86 platforms, and even fewer if we exclude System-on-Module platforms. [OpenMediaVault](https://www.openmediavault.org/) currently supports ARM, which allows building a fully open-source NAS from the ground up.

### Why SATA instead of NVMe

At the end, it all comes down to the price of both drives and components used in design. RK3568 supports two PCIe Gen 2.1 lanes and additional three via ComboPHY shared with USB 3.0 and SATA 3.0. Even RK3588 supports only four PCIe Gen 3 lanes and additional three PCIe Gen 2.1 lanes via ComboPHY also shared with USB 3.0 and SATA 3.0. Building a NAS with PCIe support using currently available open source platforms allows a maximum of four PCIe Gen 3 drives running at x1 speeds and additional three running at PCIe Gen 2.1 x1 speeds. It would be much faster than SATA 3.0 even with lane limitations, but does not make sense from an economical standpoint or in terms of PCB complexity-to-performance ratio. It would require much more expensive drives while only using quarter of its potential, even less if you use more available PCIe Gen 4 drives. Therefore, I decided on SATA 3.0 as the sweet spot in drive cost, PCB complexity, part expenses, and available speed. It is also worth noting that RK3568 would not be sufficient to make use of this many PCIe drives in any other mode than JBOD, due to its 8 GB RAM maximum and available speed and cores. RK3588, while being a better candidate from a capability standpoint, would be much more expensive to use in this design.

### Why only 4GB of RAM

Due to current market prices, 4GB is the sweet spot in price-to-performance ratio. I am also making this with Hack Club's Blueprint YSWS (You Ship, We Ship) program in mind, and they have limited resources that need to be distributed across many projects. 4GB will also be enough to handle three SATA 3.0 drives in JBOD or even basic RAID 5. 

### Why USB-C PD instead of barrel jack

Short answer: It's due to USB-C standardization
Long answer: USB-C is a widely used standard. It is much easier to find a reliable 65W USB-C power brick than to find a specific barrel jack power supply.

### Why 8 layers

Due to many impedance-controlled interfaces, six layers would be tight to design with and would increase the risk of errors in the PCB design.

### Why non-NDA components only

I am a teenager whose hobby is electrical engineering. I don't have my own company nor plans to sell my project at this stage. Also, to fully document my projects, I can't use NDA components as it would violate the agreement.

## Directory overview

- 3D case files as well as Fusion360 project files are available in `/3D`
- KiCad project files are available in `/KiCad Project Files`
- Images are available in `/Images`
- BOM is available in `/BOM.csv` and at the end of README
- Gerber files are available in `/Gerbers`
- Documentation is available in `/Docs`

## Parts used

- **CPU:** RK3568 - Quad-core Cortex-A55 SoC
- **Ethernet PHY:** KSZ9031RNXIA - RGMII Gigabit PHY
- **RAM:** B3221XM3BDGVI-U - LPDDR4x 4GB chip
- **On-board storage:** SFEM016GB2ED1TO-I-5E-111-STD - eMMC 5.1 16GB chip
- **USB-PD controller:** STUSB4500QTR - Standalone PD sink controller
- **20V to 5V buck:** SiC431AED-T1-GE3 - 24A Buck DC-DC voltage regulator
- **5V to 3.3V, 1.8V and 1.1V buck:** AP61302Z6-7 - Small 3A Buck DC-DC voltage regulator
- **1.1V to 0.6V LDO**: TPS7A1006PDSER - Small 300mA 0.6V Low Dropout voltage regulator
- **CPU, GPU and NPU bucks:** MP8869NGL-P - 12A I2C controlled Buck DC-DC voltage regulator

## Development tools

- KiCad for EDA work
- Fusion360 Educational for 3D work

## Features

- 3 SATA III ports supporting 2.5-inch drives
- USB-C powered (20V 3.25A)
- RJ45 GbE Ethernet port with integrated magnetics
- MicroSD card slot
- 16GB eMMC 5.1 storage
- 4GB LPDDR4x RAM
- Open source
- Full documentation

# Documentation

See [here](Docs/README.md)

## Disclaimer

Docs are in the making, therefore, there are many empty or not finished files. It will be systematically updated until finished.

# Blog post

Coming soon!

# Project status

- Schematic: Finished
- PCB: In the works
- Docs: In the works
- 3D case: Not started
- Blog post: Coming soon

# Images

Coming soon!

# License

## PCB / Schematic License

All files in `/PCB`, `/Schematic` and `/Gerbers` folders and their subsequent subfolders are licensed under the CERN Open Hardware License v2 (Weakly Reciprocal).

See `/Licenses/CERN-OHL.txt` for full terms.

## 3D files, images and documentation License

All files in `/3D`, `/Images` and `/Docs` folders and their subsequent subfolders are licensed under the CC-BY 4.0 License.

See `/Licenses/CC-BY-4.0.txt` for full terms

# BOM

BOM will come after i finish up the schematic and PCB!



© 2026 emb3rcia

Hardware: CERN OHL v2
3D & Images: CC BY 4.0
