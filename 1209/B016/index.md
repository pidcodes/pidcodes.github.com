---
layout: pid
title: Logic Boole 16
owner: NearFieldSupply
license: CERN-OHL-S-2.0, MIT, GPL-3.0-or-later
site: https://nearfieldsupply.com/boards/logic-boole-16/
source: https://github.com/mgwalkerjr95/logic-boole-16
---
A 16-channel USB 3 logic analyzer: 200 MS/s on 16 channels, 750 MS/s on 4. An Infineon EZ-USB FX3 carries the
samples from a Xilinx Spartan-6 FPGA to the computer over one vendor interface with a bulk endpoint. The FX3 has
no flash memory: the host software loads the firmware into its RAM each time the board is plugged in, and the
board then appears with this ID. The board is drawn in KiCad and the FPGA design is Verilog (both
CERN-OHL-S-2.0); the firmware (MIT) and the host software for macOS and Linux (GPL-3.0-or-later) are in the
same repository.
