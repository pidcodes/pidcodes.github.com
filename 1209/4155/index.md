---
layout: pid
title: Auris Pod
owner: JHack93
license: GPL-3.0-or-later
site: https://github.com/JHack93/Auris
source: https://github.com/JHack93/Auris
---
A round touch control that mutes and sets the volume of any audio device on a Windows PC, microphones included. It is a Waveshare RP2350-Touch-AMOLED-1.43 board running the Auris firmware (C, Pico SDK, TinyUSB, LVGL), which enumerates as a vendor-class device with Microsoft OS 2.0 descriptors, so Windows binds WinUSB and no driver has to be installed. The Windows software (Auris Service and Auris Nexus) finds Pods by this VID/PID.
