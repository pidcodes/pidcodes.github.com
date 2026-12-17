---
layout: pid
title: EPROM Programmer
owner: henols
license: MIT
site: https://github.com/henols/firestarter
source: https://github.com/henols/firestarter_fw
---
Firestarter programs EPROM, Flash and SRAM devices. It runs on a microcontroller board with the
RURP (Relatively-Universal-ROM-Programmer) shield. This PID is for the Firestarter firmware on
the PY32F071 MicroPetal Uno board, which has native USB: one USB CDC-ACM interface that carries
the Firestarter command protocol. The host CLI (https://github.com/henols/firestarter_app) and the
desktop UI (https://github.com/henols/firestarter_ui) find the programmer by this identity.
