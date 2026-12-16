---
layout: pid
title: Hantek 2xx2 open firmware
owner: anarsoul
license: GPL-3.0
site: https://github.com/anarsoul/hantek2xx2-fw
source: https://github.com/anarsoul/hantek2xx2-fw
---
Open source replacement firmware for the Hantek 2C42, 2C72, 2D42 and 2D72
handheld oscilloscopes (STM32F103 and a Lattice MachXO2 FPGA), written in Rust
on embassy. On USB it is a CDC ACM serial port for remote control with SCPI
commands. Users install it themselves through the scope's own DFU bootloader,
which it keeps.
