---
layout: pid
title: beamdump
owner: regulad
license: AGPL-3.0-or-later
site: https://github.com/regulad/beamdump
source: https://github.com/regulad/beamdump
---
beamdump is an open-source Windows program that gives the computer a
playback device that plays nowhere, so that a program's audio can go
somewhere silent without muting anything the user hears.

The device is a software-defined USB Audio Class 2 speaker, emulated with
the usbip-audio Rust crate, served over USB/IP on the loopback interface and
attached through usbip-win2, so that Windows' in-box audio driver presents
it as a speaker. A stable PID keeps it apart from unrelated USB and USB/IP
devices on users' systems, and lets Windows keep its settings, so that a
program set to play to it finds it again.
