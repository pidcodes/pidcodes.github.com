---
layout: pid
title: CardputerFIDO
owner: tomartin-42
license: MIT
site: https://github.com/tomartin-42/CardputerFIDO-Zero
source: https://github.com/tomartin-42/CardputerFIDO-Zero
---
CardputerFIDO is an experimental FIDO2 (CTAP 2.0) and U2F authenticator
written in Python for the M5Stack Cardputer Zero. It uses the Linux USB
gadget subsystem to expose a single FIDO HID interface. Users review
requests on the built-in display and confirm them with the keyboard.

This is a software-only project for an existing third-party device.
Each installation exposes the same HID report descriptor. A project PID
would let users distinguish the authenticator from other USB functions
on the same board in diagnostics and device access rules, without
requesting a separate PID for each installation.
