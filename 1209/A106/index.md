---
layout: pid
title: Remote Input
owner: AloGO
license: MIT
site: https://alogo.io.vn/
source: https://github.com/tech14vn-pixel/alogo-usb-hid
---
A software-only USB keyboard and mouse. AloGO is a remote support application, and some programs on
the assisted PC ignore input injected in software, so the owner of that PC can turn this device on.
It is a composite HID device with a boot keyboard and an absolute mouse, written in Rust and served
over USB/IP on the loopback interface. Windows drives it with its own HID drivers.

There is no board and no firmware: the descriptors and the complete device logic are in the source
linked above. The virtual host controller, usbip-win2, is a separate project and is not covered by
this request.

Every installation presents the same device, so one fixed product ID is enough.
