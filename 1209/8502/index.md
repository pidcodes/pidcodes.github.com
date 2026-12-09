---
layout: pid
title: SteFly Rotary Panel
owner: SteFly.aero
license: MIT (firmware)
site: https://stefly.aero/
source: https://github.com/OpenSoaring/RotaryPanel-SteFly/

hidden: false
---

# {{ page.title }}

* Manufacturer: SteFly
* Project URL: <https://github.com/OpenSoaring/RotaryPanel-SteFly>
* License: MIT (firmware)

USB-HID keyboard / mouse panel with two rotary encoders and three push
buttons for sailplane navigation computers running
[OpenSoar](https://github.com/OpenSoaring/OpenSoar),
[XCSoar](https://xcsoar.org/) or [OpenVario](https://www.openvario.org/).
Built around an ATmega32U4 (Arduino Leonardo compatible), mounted in the
instrument panel of gliders.

Turning and pressing the knobs and the buttons is translated into
keystrokes (arrow keys, function keys, Escape, Return) and mouse movements
that the navigation software interprets as menu / map / pilot-event
commands. The panel shares its firmware core
([RemoteCore](https://github.com/OpenSoaring/RemoteCore-SteFly)) with the
SteFly Stick Remote (1209/8500), but has its own product id so that the
host can tell the two devices apart when both are connected.

Firmware source code: see the project URL above.
Product information: <https://stefly.aero/product/stefly-rotary-input-modul/>
