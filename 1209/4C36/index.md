---
layout: pid
title: Virtual Bluetooth HCI Controller
owner: WinClip
license: MIT
site: https://github.com/hyphy-void/WinClip
source: https://github.com/hyphy-void/WinClip/tree/c212e19ede0057a2b3b639ef02002ed74942f630840c40b22e943a39292c01e4/player
---

This software-only USB Bluetooth controller exposes a local HCI interface to the Windows Bluetooth stack. The WinClip process multiplexes a physical Bluetooth radio between its L2HC stream and the other devices managed by Windows. This PID identifies the virtual HCI device. The physical radio keeps its own USB identity.
