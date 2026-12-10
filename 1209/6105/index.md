---
layout: pid
title: PicoGitWeather
owner: Shirayuki
license: MIT
site: https://m1r4i.com/work/PicoGitWeather
source: https://github.com/m1r4i/Pico-Git-Weather
---
A desktop display built on a Raspberry Pi Pico WH with a 1.47" ST7789 LCD, running MicroPython. It shows a clock, local weather, and the commit count of a Git (Gitea) branch, plus an optional "now playing" screen fed from a PC. The device exposes a USB CDC data interface (alongside the MicroPython REPL) that the PC-side sender uses to push the current track; this PID identifies that interface.
