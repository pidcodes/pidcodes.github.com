---
layout: pid
title: Virtual Microphone
owner: CrossFX
license: AGPL-3.0-or-later
site: https://github.com/blackixxce12/CrossFX
source: https://github.com/blackixxce12/CrossFX/tree/experiment/usb-microphone/crates/crossfx-usbmic
---
A software-only USB microphone. CrossFX cleans up the voice from a real microphone, and other
programs record the result from this one. It is a capture-only USB Audio Class 1 device with one
48 kHz, 16-bit stereo stream, written in Rust and served over USB/IP on the loopback interface.
Windows drives it with its own USB audio class driver.

There is no board and no firmware: the descriptors and the device logic are in the source linked
above. The virtual host controller, usbip-win2, is a separate project and is not covered by this
request.

Every installation presents the same device, so one fixed product ID is enough. Windows needs it to
recognise the microphone after a reconnect and to keep its settings apart from those of other
devices.
