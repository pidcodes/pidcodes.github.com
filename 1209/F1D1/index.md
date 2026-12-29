---
layout: pid
title: Pico Fido for GNPE Pocket-Dongle-S3
owner: mirevo-ai
license: AGPL-3.0
site: https://github.com/mirevo-ai/gnpe-pico-fido
source: https://github.com/mirevo-ai/gnpe-pico-fido
---

A modified build of Pico Fido, the open-source FIDO2/WebAuthn security key firmware, for the GNPE Pocket-Dongle-S3 — an off-the-shelf ESP32-S3 USB dongle with a 0.96" ST7735 LCD (80x160), sold by the GNPE Board Factory store on AliExpress (https://www.aliexpress.com/item/1005008896509314.html). Compared to upstream Pico Fido v8.0 it adds an LCD driver with a status display and brightness fade-out, and removes the WebUSB descriptor so Chromium browsers stop showing a "device detected" landing-page notification on every plug-in. This project is the firmware only; it runs on the unmodified commercial board. Not a FIDO Alliance certified product — positioned as a learning platform and a backup key.
