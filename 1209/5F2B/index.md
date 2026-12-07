---
layout: pid
title: SUF2BOOT Bootloader
owner: djwinter29
license: BSD-3-Clause
site: https://djwinter29-oss.github.io/suf2/
source: https://github.com/djwinter29-oss/suf2
---

SUF2BOOT is the USB mass-storage update mode of the SUF2 bootloader. On supported boards, including the Raspberry Pi Pico and Pico 2, the bootloader presents a drive named `SUF2BOOT`. Users copy a signed `.suf2` firmware file to the drive, and the bootloader verifies the firmware before booting it.

This PID identifies SUF2 bootloader builds published by the project across supported boards while they are in USB update mode. It does not identify the application after boot and is not a general-purpose PID for third-party devices that use the SUF2 library or file format.
