---
layout: pid
title: netdmd LED display
owner: ekrauser
license: MIT
site: https://github.com/ekrauser/netdmd
source: https://github.com/ekrauser/netdmd
---
Open source firmware that turns a 128x32 RGB LED dot-matrix display (an ST NUCLEO-F439ZI on a PIN2DMD V4 shield with two HUB75 panels) into a network display for everyday use, Home Assistant and virtual pinball. On USB it is a CDC-NCM network adapter with the display behind it, which Windows 11 sets up with its built-in driver through a Microsoft OS 2.0 descriptor. Written in C++ with PlatformIO, TinyUSB and LwIP.
