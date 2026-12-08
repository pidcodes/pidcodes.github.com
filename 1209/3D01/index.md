---
layout: pid
title: Orbi SpaceMouse
owner: WilliTourt
license: MIT
site: https://github.com/WilliTourt/Orbi-SpaceMouse
source: https://github.com/WilliTourt/Orbi-SpaceMouse
---
A dual mode 6DOF space mouse for CAD and 3D software.

Hardware: ESP32-S3, three TMAG3001 three axis hall sensors paired with three
magnets for six axis sensing, AXP202 power management, USB-C power and charging,
ten WS2812 ring indicator LEDs and two buttons. PCB and mechanical files live in
the Hardware directory.

Software: firmware built on ESP-IDF v6.1, exposing a standard HID multi axis
controller report plus a BLE configuration channel for R/W settings,
issuing commands and streaming status.
The host side is OrbiStudio, a Qt configuration application.

双模 6DOF 空间鼠标，用于 CAD 与三维软件。

硬件：ESP32-S3、三颗 TMAG3001 三轴霍尔传感器配合三颗磁铁构成六轴检测，
AXP202 电源管理，USB-C 供电与充电，10 颗 WS2812 环形指示灯，两颗按键。
PCB 与结构文件在 Hardware/ 目录。

软件：固件基于 ESP-IDF v6.1，提供标准 HID 多轴控制器报告以及一条 BLE 配置通道
（读写配置、下发命令、上传状态）。主机端是 Qt 编写的 OrbiStudio 配置工具。
