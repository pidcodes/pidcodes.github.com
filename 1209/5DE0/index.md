---
layout: pid
title: Sharp Pocket Interface
owner: tinue
license: GPL-3.0-or-later
site: https://github.com/tinue/Sharp-Data-Exchange-Hardware
source: https://github.com/tinue/Sharp-Data-Exchange-Hardware
---
Connects the 11-pin port of a Sharp pocket computer, such as the PC-1403, to USB. To the pocket computer it is a CE-140F disk drive, a CE-126P printer and a cassette interface. The drive and the printer use USB serial, with the program `sde` on the computer; the cassette interface is a USB sound card. It is built from a Raspberry Pi Pico (RP2040) and two SN74AHCT125N level shifters, with firmware in C++ on the Pico SDK and TinyUSB. The schematic, the wiring and the firmware are in the same repository, all under GPL-3.0-or-later.
