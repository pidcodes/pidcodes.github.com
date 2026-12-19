---
layout: pid
title: LM USB-C Tester
owner: lassmachen
license: MIT, CERN-OHL-P-2.0
site: https://github.com/lassmachen/usb-c-emarker-tester
source: https://github.com/lassmachen/usb-c-emarker-tester
---
USB-C cable tester that reads the e-marker chip of a cable. Based on the WCH
CH32X035 (RISC-V with integrated USB PD PHY): the firmware sends Discover Identity
on SOP' and reports the cable data over USB CDC to a cross-platform companion app
(C# / Avalonia).
