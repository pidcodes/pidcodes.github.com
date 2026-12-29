---
layout: pid
title: Biwamasu Mixer
owner: mugicha-xtx
license: MIT
site: https://github.com/mugicha-xtx/biwamasu-mixer
source: https://github.com/mugicha-xtx/biwamasu-mixer
---
PC-side digital audio mixer, Core 1 SRAM 11-band parametric EQ DSP, and raw
capture unit (`U2`, `firmware/rx-mixer`) of the Biwamasu Mixer hardware
assembly (`Pimoroni Pico Omnibus` + RP2350 + `Pimoroni Pico Audio Pack`
`PCM5100A` I2S DAC / `PAM8908` headphone amp; MIT-licensed schematic and BOM in
`hardware/README.md` and `hardware/schematic.svg`). Linked to the console-side
TX bridge (`U1`) via 3-wire 3 Mbps full-duplex UART (`GP1` RX, `GP0` TX,
`GND`). Enumerates as a Dual-UAC 2.0 48 kHz composite audio device (PC stereo
mix playback + pre-EQ raw console line capture with 0 dB max Feature Unit +
voice-chat line output to console with UAC2 jack detection) and Vendor HID
controller for browser WebHID configuration and 6-slot onboard profile storage.
