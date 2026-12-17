---
layout: pid
title: LyAudio Microphone
owner: lyaudio
license: Apache-2.0
site: https://github.com/JadeWithinInk/LyAudio
source: https://github.com/JadeWithinInk/LyAudio
---

LyAudio Microphone is a software-only USB Audio Class 2.0 capture device. It
presents a mono microphone to Windows through a USB/IP server bound to loopback.
The separately installed usbip-win2 host controller imports the device, and
the Windows USB Audio Class driver provides the recording endpoint.

The public Windows implementation includes the USB descriptor configuration and
references the open-source usbip-audio library that generates the UAC2
descriptors. A single registered identity lets Windows distinguish the LyAudio
device model from other devices and keep the same identity across updates and
installations.
