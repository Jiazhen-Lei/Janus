# Janus Firmware

This directory contains the firmware-side materials for the staged Janus release. The full FPGA Verilog and MCU control code will be released after the paper review process permits a complete open-source package. For now, this directory includes selected prebuilt binaries used by the paper case studies.

## Current Contents

```text
firmware/
|-- README.md
`-- bin/
    |-- 80211AMP.bin
    `-- 3GPP.bin
```

| File | Purpose |
| --- | --- |
| [bin/80211AMP.bin](./bin/80211AMP.bin) | Prebuilt image for the IEEE 802.11AMP PHY-layer case study. |
| [bin/3GPP.bin](./bin/3GPP.bin) | Prebuilt image for the 3GPP A-IoT PHY-layer case study. |

The binaries are provided for early inspection and staged artifact organization. Full flashing commands, board revisions, programmer settings, and source-level reproduction steps will be added with the complete release.

## Firmware Architecture

Janus uses a heterogeneous MCU + FPGA design:

- The **FPGA** runs the timing-critical software-defined baseband.
- The **MCU** acts as the system controller, parameter interpreter, power manager, LO driver, sensor manager, and host interface.

This split keeps high-speed waveform generation in hardware while keeping experiment control accessible through register updates.

## FPGA Verilog Stack

The FPGA firmware implements the SD-Baseband and the MCU-FPGA interaction endpoint. The planned source release will include Verilog modules for:

- **Synchronization / wake-up logic:** receives timing events and downlink OOK decisions from the low-power receiver path.
- **Universal modulator:** maps protocol parameters and payload bits into baseband control streams.
- **Digital frequency synthesizer:** generates programmable frequency-shift and symbol timing signals.
- **Mode control outputs:** drives `BB[n]` and `BB_Mode[n]` for the shared active-passive RF front-end.
- **Register bank endpoint:** accepts decoded parameter frames from the MCU and updates runtime configuration.
- **Protocol profiles:** parameter sets for 802.11AMP, 3GPP A-IoT, BLE advertising, and additional examples.

The baseband model is parameterized around symbol timing and modulation terms such as phase, frequency, chirp rate, sample count, and payload fields. This is the mechanism that lets Janus switch protocols without rebuilding protocol-specific FPGA images for every minor experiment.

## MCU Control Stack

The MCU firmware runs on the MSP430FR5969 in the Janus prototype. It owns the Janus register bank and translates host-level configuration into hardware actions.

Planned source modules:

- **Host UART interface:** receives parameter updates from a PC-side terminal or script.
- **Parameter interpreter:** validates and maps user parameters into hardware commands.
- **FPGA interface driver:** sends configuration frames to the FPGA over a custom synchronous four-wire interface.
- **LO / PLL driver:** configures the fractional-N PLL through SPI.
- **Power-domain manager:** enables and disables FPGA, RF, LO, sensor, and regulator domains.
- **Energy manager:** supports timing-driven duty cycling and energy-exhaustion operation.
- **Sensor hooks:** exposes optional sensor sampling and packetization paths.

The MCU is also responsible for sequencing the system. In a typical active-mode startup, it wakes, enables the FPGA domain, configures the FPGA, powers and configures the PLL, then starts the communication task. Passive mode follows the same flow but does not need the PLL startup delay.

## MCU-FPGA Interaction Frame

Janus uses a compact frame format for MCU-FPGA communication:

```text
Preamble: 24 bits, 0xE256E2
ID:       8 bits
Type:     8 bits
Data:     8 to 128 bits
```

The preamble provides synchronization, the ID field selects the target device or module, the Type field identifies the parameter class, and the Data field carries payload or configuration values.

## Parameter Categories

| Category | Example parameters |
| --- | --- |
| Communication | `Com.mode`, `Protocol`, `Sample_rate`, `Symbol_len`, `Data_len`, `Data` |
| RF / LO | `Frequency`, `Power`, reference divider options, lock-detect options |
| Energy | `En.mode`, `LDO_FPGA`, `LDO_RF`, `SW_LO`, sleep timing |
| Sensor | `Sensor_type`, `Sensor_en`, `Sensor_rate`, `Sensor_ID` |

## Expected Development Flow After Full Release

1. Select a protocol profile or create a new parameter set.
2. Build the FPGA Verilog project for the target board revision.
3. Build the MCU firmware with the matching register definitions.
4. Flash the FPGA image and MCU firmware.
5. Use the host-side tool to update Janus registers over UART.
6. Validate the RF output or backscatter behavior with a conducted or shielded setup.
7. Record BER, goodput, PRR, power, and harvesting traces for the target experiment.

## Notes for Contributors

When the source release is available, firmware contributions should keep protocol behavior parameterized wherever possible. A new protocol should usually add a profile, register mapping, or modulator parameter set before adding protocol-specific HDL.
