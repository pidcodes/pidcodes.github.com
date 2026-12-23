---
layout: pid
title: PWM Worker
owner: Pinscape
license: BSD
site: https://github.com/mjrgh/PinscapePico/tree/main/PWMWorker
source: https://github.com/mjrgh/PinscapePico/tree/main/PWMWorker
---
Firmware for Raspberry Pi Pico that turns the Pico into an I2C-controlled,
24-channel PWM controller.  This lets a Pico be used as a substitute for a
dedicated PWM controller IC chip (TLC5940, PCA9685, etc).  The Pico can make
an attractive substitute for a dedicated PWM chip for DIY projects and
prototyping, since most of the PWM chips on the market are only available
in small-pitch SMD packages, which are difficult to hand-solder or use on
breadboards.  In addition, PWM Worker has some advanced features that make
it more flexible and configurable than most of the dedicated chips, including
some special features for its main intended application as an add-on to the
Pinscape Pico virtual pinball I/O controller.
