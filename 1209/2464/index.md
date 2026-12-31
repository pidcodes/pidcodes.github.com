---
layout: pid
title: PCIe USB open bridge
owner: Xylolabs
license: GPL-2.0-only
site: https://github.com/XylolabsInc/pcie-usb-open-driver
source: https://github.com/XylolabsInc/pcie-usb-open-driver/tree/main/firmware/ut3g
---
Open firmware for USB docks with the ASMedia ASM2464PD bridge, based on tinygrad's asm2464pd-firmware. A host program reaches the config space and BARs of the PCIe card in the dock over USB 3. The Rust host driver is in the same repository.
