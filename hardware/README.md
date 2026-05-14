# Janus Hardware

This directory documents the Janus hardware for the staged public release. The complete schematic, PCB layout, Gerber files, BOM, assembly notes, and bring-up scripts will be released after the paper review process permits a full open-source package.

## Core Board Preview

The image below shows the two-dimensional PCB view of the Janus core board.

![Janus core board PCB view](./images/board_core.jpg)

The full three-board prototype is shown in [../images/hardware.pdf](../images/hardware.pdf), and the system-level block diagram is shown in [../images/overview.pdf](../images/overview.pdf).

## Hardware Stack

The Janus prototype uses a stacked 5 cm x 5 cm PCB structure:

| Board | Role |
| --- | --- |
| Active PLL board | Generates the local oscillator for active transmission. |
| Core board | Hosts the MCU, FPGA, active-passive RF front-end, OOK receiver, regulators, and interfaces. |
| Harvesting board | Provides RF and solar harvesting paths and energy storage. |

The boards are mechanically stacked with standoffs and connected through data headers and coaxial RF links.

## Core Board

The core board is the main system board. It integrates:

- **MSP430FR5969 MCU:** system controller, register bank host, power manager, LO driver, and UART endpoint.
- **Gowin GW1N FPGA:** timing-critical SD-Baseband processor.
- **Tx RF front-end:** shared active-passive switch network that drives the antenna path.
- **Rx front-end:** low-power OOK receiver path built from an envelope detector, RC integration, and comparator.
- **Power domains:** regulators and switches for MCU, FPGA, RF, LO, and sensor rails.
- **External interfaces:** programming, UART, sensor, battery, energy, and RF connections.

## Active-Passive RF Front-End

The Janus RF front-end is designed around the observation that the same switch-based interface can serve both active and passive communication:

- In passive mode, the RF switch changes antenna impedance and reflects an incident carrier.
- In active mode, the mode path connects to the PLL output and the switch modulates the locally generated carrier.
- A 50 ohm load is used to keep the LO path well-terminated during switching.

The prototype uses an ADF4355 fractional-N PLL and a SKY13314 RF switch. This discrete implementation is intended for research validation; the paper also discusses how integrated PLL and switch designs can reduce active-mode power substantially.

See [../images/rf_frontend.pdf](../images/rf_frontend.pdf) for the RF architecture figure.

## Energy Harvesting and Power Management

The harvesting board and power tree are built to support Ambient IoT experiments where energy availability changes over time.

Prototype functions include:

- RF harvesting through a rectifier and matching network.
- Solar harvesting through an external solar panel input.
- Energy management based on a BQ25570-class harvester.
- Supercapacitor-based storage.
- Optional battery input for controlled experiments.
- MCU-controlled power-domain enable signals.

The paper evaluates both RF harvesting for passive operation and solar/light harvesting for active operation.

## PCB Design Notes

The full design files are not yet public, but the prototype follows these layout principles:

- Keep LO and RF traces short, matched, and isolated from digital switching regions.
- Use solid RF ground reference planes and dense via stitching near RF traces, SMA launches, switches, and PLL outputs.
- Separate noisy digital supplies from RF-sensitive rails with local regulation and decoupling.
- Place high-speed baseband and RF switch control routing close to the switch network.
- Keep the OOK receiver input path away from FPGA and MCU clocks.
- Provide test points for power rails, enable signals, PLL lock, FPGA clocks, UART, and baseband outputs.
- Design the power tree so the MCU can start first, then enable FPGA, RF, LO, and sensor domains in a controlled order.

## Bring-Up Checklist

The full bring-up procedure will be released with the hardware package. The expected flow is:

1. Inspect assembly, orientation, shorts, and connector continuity.
2. Power only the always-on MCU domain and verify current draw.
3. Validate each regulator and load switch independently.
4. Program the MCU and FPGA with matching firmware images.
5. Verify MCU-FPGA frame transfer with a known register update.
6. Configure the PLL and verify LO output on a spectrum analyzer.
7. Validate passive switching with a conducted or shielded carrier source.
8. Validate OOK downlink reception through the envelope detector and comparator.
9. Run protocol profiles only in a legal RF test environment.

## Planned Hardware Release

The complete release is planned to include:

- Schematics for the active PLL board, core board, and harvesting board.
- PCB layout files and Gerbers.
- BOM with manufacturer part numbers and alternatives where available.
- Assembly notes and board revision history.
- RF calibration and test procedures.
- Power characterization setup and scripts.
- Mechanical stacking and cable guidance.

## Safety and Regulatory Notes

Janus can generate or reflect RF signals across sub-6 GHz bands. Reproduce experiments with conducted links, shielding, attenuation, or locally authorized spectrum. Do not radiate in licensed bands without permission.
