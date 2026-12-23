---
layout: pid
title: headless-mic Virtual Camera
owner: MichaelBehle
license: MIT
site: https://github.com/MichaelBehle/headless-mic
source: https://github.com/MichaelBehle/headless-mic
---
headless-mic is an open-source macOS app that makes an iPhone available as a
wireless microphone on Macs without a built-in camera and microphone.

It implements a software-defined USB video device, served over USB/IP on the
loopback interface only. The device delivers no picture. macOS enumerates it as
a USB camera and then offers the user's iPhone as a wireless microphone. The
USB descriptors and the USB/IP device server are part of the public source.
There is no custom PCB or physical firmware.
