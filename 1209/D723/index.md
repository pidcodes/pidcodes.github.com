---
layout: pid
title: STM32H723 main controller
owner: DriveLink
license: Apache-2.0
site: https://drivelinkorg.github.io/drivelink_v2/
source: https://github.com/drivelinkorg/drivelink_v2
---
The DriveLink main controller firmware for the STM32H723, first on the WeAct MiniSTM32H723 board. It runs the motion control loops and presents one USB CDC-ACM port, through which the DriveLink app, command line client and Linux agent configure, monitor and control the device. The firmware runs on an off-the-shelf board; there is no DriveLink hardware design.
