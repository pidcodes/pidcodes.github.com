---
layout: pid
title: UEFI USB Disk
owner: gahingwoo
license: BSD-2-Clause-Patent
site: https://github.com/gahingwoo/edk2-extras
source: https://github.com/gahingwoo/edk2-extras
---
USB disk mode of open source UEFI (EDK2) firmware for Rockchip single-board
computers. Chosen in the firmware menu, the board shows its eMMC, NVMe drive or
SD card to a PC as a USB mass storage device (Bulk-Only Transport, SCSI), so
that an operating system image can be written without a vendor tool or driver.
The USB device stack is UsbDiskModeDxe in edk2-extras; the firmware for each
board is in edk2-rk3576, edk2-rk3588 and quartz64_uefi.
