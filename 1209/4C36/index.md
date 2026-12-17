---
layout: pid
title: Virtual Bluetooth HCI Controller
owner: WinClip
license: MIT
site: https://github.com/hyphy-void/WinClip
source: https://github.com/hyphy-void/WinClip/tree/928f4b5201cce4dacc561b15218eac08a1f2e937eb2485e61851849b0f1e4a44/player
---

This software-only USB Bluetooth controller exposes a local HCI interface to the Windows Bluetooth stack. The WinClip process multiplexes a physical Bluetooth radio between its L2HC stream and the other devices managed by Windows. This PID identifies the virtual HCI device. The physical radio keeps its own USB identity.
