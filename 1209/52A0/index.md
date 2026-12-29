---
layout: pid
title: Biwamasu Mixer TX
owner: mugicha-xtx
license: MIT
site: https://github.com/mugicha-xtx/biwamasu-mixer
source: https://github.com/mugicha-xtx/biwamasu-mixer
---
Console-side USB audio bridge unit (`U1`, `firmware/tx-bridge`) of the
Biwamasu Mixer dual-MCU hardware audio mixer assembly (MIT-licensed schematic,
BOM, and pin-to-pin netlist in `hardware/README.md` and
`hardware/schematic.svg`). Interconnects a dedicated RP2350 bridge module with
the PC-side Omnibus/DAC mixer unit over an isolated-power, 3-wire, 3 Mbps
full-duplex UART DMA link (`GP0` TX, `GP1` RX, `GND`). Enumerates as a UAC 1.0
48 kHz USB headset (16-bit stereo speaker sink + dynamically enumerated 16-bit
mono voice-chat microphone source) plus a Vendor HID diagnostics/update
interface.
