---
layout: pid
title: Tuelo Virtual Mouse
owner: oviano
license: MS-PL
site: https://github.com/oviano/tuelo-virtual-mouse
source: https://github.com/oviano/tuelo-virtual-mouse
---
A root-enumerated virtual HID mouse for Windows, used by Tuelo (https://github.com/oviano/tuelo). It is a
mouse that never moves: while a Windows PC with no mouse of its own is viewed remotely through Tuelo, Tuelo
switches it on so that Windows draws the pointer (a sign-in screen with no mouse present draws none), and switches
it off when the viewing ends.

It is a UMDF 2 HID minidriver over Microsoft's MsHidUmdf, derived from Microsoft's vhidmini2 sample
(Windows-driver-samples) and licensed MS-PL like the sample. It presents one boot-protocol three-button relative
mouse and never reports any input.

The project is software-only: there is no physical hardware or firmware, and every installation presents the same
virtual device. The vendor and product ids are returned as the device's HID attributes, from which Windows builds
its hardware ids. A fixed, registered VID/PID is needed so the device does not share the vhidmini2 sample's
placeholder ids (DEED/FEED) with every other driver built from that sample, and so it cannot collide with other
projects using the shared testing PID (1209/0001). Per-user PIDs would not make sense here, since one signed driver
package is installed everywhere, the same situation as 1209/6ABB (Gabbro). This request covers one fixed mouse
descriptor; it does not emulate another manufacturer's device.
