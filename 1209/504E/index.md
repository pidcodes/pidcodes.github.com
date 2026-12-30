---
layout: pid
title: Virtual Microphone
owner: pinnace
license: Apache-2.0
site: https://pinnace.app/
source: https://github.com/hiouttime/PinnaceHost/tree/main/Windows/src/microphone
---
Pinnace Host is the open-source program that runs on a computer controlled with Pinnace, a remote desktop.

On Windows it emulates a USB Audio Class 1 microphone, in software only, which it serves over USB/IP on the computer's
own loopback address and plugs into the usbip-win2 virtual host controller. Applications on that computer record from it
what the microphone of the connected phone or tablet picks up.
