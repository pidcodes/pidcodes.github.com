---
layout: pid
title: board
owner: playplisp
license: MIT OR Apache-2.0 (firmware), CERN-OHL-P-2.0 (hardware)
site: https://playplisp.com
source: https://github.com/playplisp/plisp
---
Every board running p'lisp firmware (the p'lisp calculator on an RP2350, and ESP32-S3 boards) presents this one USB
device: a CDC-ACM serial port and a vendor-specific interface, each carrying an nREPL (bencode) to the board's
Clojure-like language, and a small USB drive for programs. Hardware design (KiCad schematic and layout):
https://github.com/playplisp/plisp/tree/main/hw/calc-board. One id on every chip lets the browser workbench and the
plisp command line tool find any p'lisp board without a per-board list.
